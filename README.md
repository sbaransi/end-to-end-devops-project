# End-to-End DevOps Project (Flask)

A small Flask API that goes through a complete local CI/CD and GitOps flow:

Developer push → GitHub Actions (lint, security scan, tests, Docker build) → Docker Hub → GitOps repository → Argo CD → Kubernetes (Kind) → Service → NGINX Ingress

- Code repository (this one): <https://github.com/sbaransi/end-to-end-devops-project>
- GitOps repository: <https://github.com/sbaransi/end-to-end-devops-gitops>
- Docker Hub image: <https://hub.docker.com/r/sammybaransi537/end-to-end-devops-project>

The Kubernetes side runs on one laptop: Windows 11, WSL2 Ubuntu, Docker Desktop and a Kind cluster named `end-to-end-lab`.
CI runs on GitHub Actions (GitHub's servers). Until October 2026 CI ran on Jenkins inside the cluster; that setup is kept below for reference.

## Architecture

```mermaid
flowchart LR
    dev[Developer] -->|git push| code[GitHub: code repo, branch dev]
    code --> gha[GitHub Actions]
    gha -->|docker push :gha-RUN_NUMBER| hub[Docker Hub]
    gha -->|helm template, commit systems/hr/dev/APP.yaml| gitops[GitHub: GitOps repo, branch main]
    gitops --> argocd[Argo CD ApplicationSet systems-manifests]
    argocd --> k8s[Kubernetes: namespace hr]
    hub -->|image pull| k8s
    k8s --> ingress[NGINX Ingress on port 8080]
```

## Repository layout

| Path | What it is |
|---|---|
| `app.py` | Flask application |
| `requirements.txt` | Python packages for the app |
| `tests/test_app.py` | Pytest tests |
| `Dockerfile` | Multi-stage image for the app |
| `.github/workflows/ci.yml` | CI pipeline (GitHub Actions), the active one |
| `Jenkinsfile` | Previous CI pipeline (Jenkins), kept for reference, no longer used |
| `helmchart/` | Helm chart. CI renders it with `helm template` into the GitOps repo. Also used for the manual Helm deploy |
| `helmchart/values-dev.yaml`, `values-qa.yaml`, `values-prd.yaml` | Per-environment settings: replicas, CPU/memory, ingress host |
| Terraform | In its own repository: <https://github.com/sbaransi/end-to-end-devops-terraform> (builder EC2, SSH key, security group, Docker via user-data) |
| `jenkins-custom/` | Jenkins controller image and Helm values (previous CI) |
| `jenkins-agent-custom/` | Jenkins build agent image (previous CI) |

## The application

The app listens on port **5001** (set by the `FLASK_PORT` environment variable).

| Endpoint | Response |
|---|---|
| `GET /` | HTML welcome message |
| `GET /health` | `{"application": "running", "status": "healthy"}` |

### Run with Python

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
python app.py
```

In another terminal:

```bash
curl http://localhost:5001/
curl http://localhost:5001/health
```

### Run the checks locally

These are the same checks GitHub Actions runs:

```bash
. .venv/bin/activate
pip install flake8 bandit pytest
flake8 app.py tests
bandit -r app.py
python -m pytest -v
```

Use `python -m pytest` (not just `pytest`) so Python can find `app.py` in the project folder.

### Run with Docker

```bash
docker build -t end-to-end-devops-project:local .
docker run --rm -p 5001:5001 end-to-end-devops-project:local
curl http://localhost:5001/health
```

## CI pipeline (GitHub Actions)

The pipeline is `.github/workflows/ci.yml`. It runs on GitHub's servers:

- automatically on every push to the `dev` branch,
- or by hand: **Actions** tab → **CI** → **Run workflow**.

Results: <https://github.com/sbaransi/end-to-end-devops-project/actions>

| Job | What it does |
|---|---|
| Linting (Flake8) | Checks the code style. Runs **in parallel** with the security scan |
| Security Scan (Bandit) | Looks for security problems in `app.py` |
| Unit Tests (Pytest) | Runs the tests. Starts only when both checks passed |
| Build and push Docker image | Builds the image and pushes `sammybaransi537/end-to-end-devops-project:gha-<run number>` and `:latest` |
| Update GitOps repository | Checks out this repo and the GitOps repo, installs Helm, renders the chart with `helm template` into `systems/hr/dev/end-to-end-devops-project.yaml` of the GitOps repo, commits as "GitHub Actions" and pushes to `main`. If the file did not change (a re-run), it skips the commit |

Image tags start with `gha-` so they never clash with the old Jenkins tags (`1`, `2`, ... `8`).

### How CI updates the GitOps repository

The GitOps repository holds **plain Kubernetes manifests**, not Helm values. CI turns the chart into
manifests with `helm template` (the same command works on your laptop):

```bash
helm template end-to-end-devops-project ./helmchart \
  -f helmchart/values-dev.yaml \
  --set image=sammybaransi537/end-to-end-devops-project \
  --set tag=gha-<run number> \
  > ../end-to-end-devops-gitops/systems/hr/dev/end-to-end-devops-project.yaml
```

- `end-to-end-devops-project` is the release name (`APP_NAME`), so the objects are called
  `end-to-end-devops-project-deploy`, `-svc`, `-cm` and `-ingress`.
- `hr` is the department (`DEPARTMENT`). Argo CD deploys the file into the namespace `hr`.
- `values-dev.yaml` holds the dev settings. The image and tag come from `--set`.

After the last job, Argo CD sees the changed file and rolls out dev
(about 3 minutes, or click **Refresh** in Argo CD). qa and prd are promoted by hand with a pull request in the GitOps repo
(see its README).

### GitHub Actions secrets

Create these in the code repository: **Settings → Secrets and variables → Actions → New repository secret**. Never put them in Git.
GitHub hides them in the logs.

| Name | Value |
|---|---|
| `DOCKERHUB_USERNAME` | Docker Hub username (`sammybaransi537`) |
| `DOCKERHUB_TOKEN` | Docker Hub access token with **Read & Write** |
| `GITOPS_TOKEN` | GitHub token that can **write** to `end-to-end-devops-gitops` (classic token with `repo`) |

Pushing a change to a workflow file from WSL needs a GitHub token with the **`workflow`** scope.

## Previous CI: Jenkins (no longer used)

This section describes how CI ran before GitHub Actions. The `Jenkinsfile` is kept for reference.
Do not run Jenkins builds any more: Jenkins and GitHub Actions would both change the dev tag.

### Jenkins pipeline stages

| Stage | What it does |
|---|---|
| Checkout | Gets the code from GitHub (branch `dev`) |
| Install Dependencies | Creates a virtual environment and installs the app packages plus Flake8, Bandit and Pytest |
| Parallel Checks | **Linting** (Flake8) and **Security Scan** (Bandit) run at the same time |
| Unit Tests | Runs Pytest |
| Build Docker Image | `docker build -t end-to-end-devops-project:<build number> .` |
| Push to Docker Hub | Logs in with Jenkins credentials, pushes `sammybaransi537/end-to-end-devops-project:<build number>` and `:latest` |
| Update GitOps Repository | Clones the GitOps repo, renders the chart with `helm template` (`-f helmchart/values-dev.yaml`, image and build number with `--set`) into `systems/hr/dev/end-to-end-devops-project.yaml`, commits and pushes to `main`. Skips the commit if nothing changed |
| Post actions | Slack message to `#devops` on success or failure, `docker logout` and removal of the local images the build created |

The Docker Hub username is not written in the Jenkinsfile. It comes from the `dockerhub-creds` credential.

### Jenkins credentials

Create these in **Manage Jenkins → Credentials → System → Global credentials**. Never put them in Git.

| ID | Kind | Username | Password |
|---|---|---|---|
| `dockerhub-creds` | Username with password | Docker Hub username | Docker Hub access token (Read & Write) |
| `github-creds` | Username with password | `sbaransi` | GitHub fine-grained token for `end-to-end-devops-gitops` only, **Contents: Read and write** |

Jenkins shows both tokens as `****` in the build log.

### Slack notifications

At the end of every build Jenkins posts to the Slack channel `#devops` with `slackSend`:
`SUCCESS` (green) or `FAILED` (red), the job name, the build number and a link to the build.

What Jenkins needs for this to work:

1. **Plugin**: install **Slack Notification** (Manage Jenkins → Plugins → Available plugins).
2. **Slack app**: in your Slack workspace, add the **Jenkins CI** app (or a Slack app with a bot token,
   scope `chat:write`) and invite it to `#devops` (`/invite @Jenkins` in the channel).
   Slack shows the **workspace** name (the part before `.slack.com`) and a **token**.
3. **Credential**: Manage Jenkins → Credentials → Global → Add credentials, kind **Secret text**,
   Secret = the Slack token, ID for example `slack-token`. Never put the token in Git.
4. **System settings**: Manage Jenkins → System → **Slack**: Workspace = your workspace name,
   Credential = `slack-token`, Default channel = `#devops`. Click **Test Connection**.

If the plugin is missing, the pipeline fails with `No such DSL method 'slackSend'`.

### Jenkins job

- Type: **Pipeline**
- Definition: **Pipeline script from SCM**, Git
- Repository URL: `https://github.com/sbaransi/end-to-end-devops-project.git`
- Branch: `*/dev`
- Script path: `Jenkinsfile`

Start builds with **Build Now**. GitHub webhooks cannot reach a local cluster.

## Local Kubernetes setup

### 1. Kind cluster

Save this as `kind-config.yaml` (outside the repository is fine):

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: end-to-end-lab
nodes:
  - role: control-plane
    kubeadmConfigPatches:
      - |
        kind: InitConfiguration
        nodeRegistration:
          kubeletExtraArgs:
            node-labels: "ingress-ready=true"
    extraPortMappings:
      - containerPort: 80
        hostPort: 8080
        protocol: TCP
      - containerPort: 443
        hostPort: 8443
        protocol: TCP
    extraMounts:
      - hostPath: /var/run/docker.sock
        containerPath: /var/run/docker.sock
```

```bash
kind create cluster --config kind-config.yaml
kubectl config current-context    # kind-end-to-end-lab
```

- Port 80 was already in use on this WSL machine, so host port **8080** goes to the Ingress controller.
- The Docker socket mount lets the Jenkins agent run `docker build` with Docker Desktop. This gives Jenkins builds full control of Docker on the laptop, which is fine for a private lab only.

On the corporate network, trust the Zscaler certificate inside the Kind node (see [Zscaler](#zscaler-corporate-network-only)):

```bash
docker cp ZscalerRootCA.pem end-to-end-lab-control-plane:/usr/local/share/ca-certificates/ZscalerRootCA.crt
docker exec end-to-end-lab-control-plane update-ca-certificates
docker exec end-to-end-lab-control-plane systemctl restart containerd
```

### 2. NGINX Ingress

```bash
helm upgrade --install ingress-nginx ingress-nginx \
  --repo https://kubernetes.github.io/ingress-nginx \
  --version 4.15.1 \
  --namespace ingress-nginx --create-namespace \
  --set controller.hostPort.enabled=true \
  --set controller.service.type=NodePort \
  --set controller.publishService.enabled=false
```

`publishService.enabled=false` gives every Ingress an address. Without it the Ingresses have no address and Argo CD shows the apps as Progressing forever.

### 3. Jenkins (previous CI, optional)

Only needed to run the old Jenkins pipeline. GitHub Actions does not need anything in the cluster.

Build the two custom images and load them into Kind (each folder needs its local `ZscalerRootCA.pem`):

```bash
docker build -t jenkins-zscaler:1.0 jenkins-custom/
docker build -t jenkins-agent-custom:1.0 jenkins-agent-custom/
kind load docker-image jenkins-zscaler:1.0 jenkins-agent-custom:1.0 --name end-to-end-lab
```

Install Jenkins with Helm:

```bash
helm repo add jenkins https://charts.jenkins.io
helm repo update
helm upgrade --install jenkins jenkins/jenkins --version 5.9.58 \
  --namespace jenkins --create-namespace \
  -f jenkins-custom/jenkins-custom-image.yaml
```

Open the dashboard at <http://127.0.0.1:8082> with user `admin`:

```bash
kubectl port-forward -n jenkins svc/jenkins 8082:8080
kubectl exec -n jenkins -c jenkins jenkins-0 -- cat /run/secrets/additional/chart-admin-password && echo
```

The agent image also installs Helm (for `helm template` in the GitOps stage).
It adds the `jenkins` user to group id 1001, the group that owns `/var/run/docker.sock` on this machine. Check yours with `getent group docker`.

### 4. Argo CD

```bash
kubectl create namespace argocd
kubectl apply --server-side -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.3/manifests/install.yaml
kubectl apply -f ../end-to-end-devops-gitops/ApplicationSet/systems-manifests.yaml
```

`--server-side` is needed because the ApplicationSet CRD is too large for a normal `kubectl apply`.

Open the UI at <https://localhost:8081> (accept the self-signed certificate warning) with user `admin`:

```bash
kubectl port-forward -n argocd svc/argocd-server 8081:443
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath='{.data.password}' | base64 -d && echo
```

The environments are described in the [GitOps repository README](https://github.com/sbaransi/end-to-end-devops-gitops).

## Manual Helm deploy (Helm exercise)

`helmchart/` deploys one copy of the app to the `default` namespace.
The image comes from Docker Hub (`sammybaransi537/end-to-end-devops-project:latest`, pushed by GitHub Actions).
Resource names come from the release name (`flask-app-deploy`, `flask-app-svc` ...), and the ingress class and host
come from `values.yaml` (`ingress.className`, `ingress.host`).

```bash
helm lint ./helmchart
helm upgrade --install flask-app ./helmchart
kubectl get deploy,svc,ingress -n default
curl -H "Host: devops.local" http://127.0.0.1:8080/health
```

## Testing the deployed environments

```bash
kubectl get applications -n argocd        # hr-dev-end-to-end-devops-project
kubectl get deploy,pods,svc,endpoints,ingress -n hr
curl -H "Host: dev.devops.local" http://127.0.0.1:8080/
curl -H "Host: dev.devops.local" http://127.0.0.1:8080/health
```

For a browser, add this line to `/etc/hosts` in WSL and to `C:\Windows\System32\drivers\etc\hosts` in Windows:

```text
127.0.0.1 devops.local dev.devops.local qa.devops.local prd.devops.local
```

Then open <http://dev.devops.local:8080/health>.

## Git workflow

feature branch → dev → pull request → main

```bash
git switch dev
git pull
git switch -c feature/my-change
# edit, run the checks, then commit
git push -u origin feature/my-change
git switch dev
git merge --no-ff feature/my-change
git push origin dev            # GitHub Actions starts by itself
```

When dev works, open a pull request from `dev` to `main` on GitHub and merge it.

## Zscaler (corporate network only)

This laptop is behind Zscaler, which inspects HTTPS traffic with its own root certificate. Tools that don't trust that certificate fail with errors such as `x509: certificate signed by unknown authority` or `PKIX path building failed`.

The certificate (`ZscalerRootCA.pem`) is a local file. `.gitignore` ignores `*.pem` and `*.crt`, and it must never be committed.

| Where | How it is trusted |
|---|---|
| Kind node (image pulls) | Copied to `/usr/local/share/ca-certificates/`, then `update-ca-certificates` and a containerd restart |
| Jenkins controller (plugin downloads) | Imported into the Java truststore in `jenkins-custom/Dockerfile` |
| Jenkins agent (pip, git) | Added to the system certificate store in `jenkins-agent-custom/Dockerfile` |

On a normal network, skip the Kind node step and remove the certificate lines from both Jenkins Dockerfiles.

## Troubleshooting

| Problem | Cause and fix |
|---|---|
| `x509: certificate signed by unknown authority` when Kind pulls images | Zscaler. Trust the certificate in the Kind node |
| `PKIX path building failed` in Jenkins | Zscaler. Use the `jenkins-zscaler:1.0` controller image |
| Nothing answers on port 80 | Port 80 is taken on this machine. Use port 8080 |
| Argo CD apps stay `Progressing` | The Ingresses have no address. Install ingress-nginx with `controller.publishService.enabled=false` |
| ApplicationSet CRD error `metadata.annotations: Too long` | Install Argo CD with `kubectl apply --server-side` |
| `docker: command not found` in the Jenkins agent | On Debian 13 install `docker-cli`, not `docker.io` |
| `permission denied` on `/var/run/docker.sock` in Jenkins | The agent user must be in the socket's group (id 1001 here) |
| GitOps push fails with 403 | The token in `GITOPS_TOKEN` can read but not write. Use a token with write access to the GitOps repository |
| `refusing to allow a Personal Access Token to create or update workflow` | The token used by `git push` in WSL needs the **`workflow`** scope |
| Re-run of all jobs fails with `nothing to commit` | Fixed: the workflow now skips the commit when the tag is already set |
| Argo CD: `TLS handshake timeout` to github.com | The cluster lost its network (often after sleep). Retry, or restart `argocd-repo-server`; if needed `wsl --shutdown` and restart Docker Desktop |
| Argo CD does not react to a Git change right away | It checks Git about every 3 minutes (no webhook) |
| `legacy builder is deprecated` in the build log | Harmless. The agent has no BuildKit, which this course does not use |

## Status

Verified on 17 October 2026 with GitHub Actions:

- The workflow was added on `feature/github-actions` and merged into `dev`. The push to `dev` started the pipeline.
- Run 2 passed all jobs: Flake8 and Bandit in parallel, Pytest, Docker build and push of `:gha-2`, and the GitOps update.
- The GitOps repository got the commit "Update dev image tag to gha-2" by GitHub Actions.
- Argo CD rolled out dev: all 5 pods run `sammybaransi537/end-to-end-devops-project:gha-2`, and `GET /health` returns 200.
- qa and prd stayed on tag 2.

Earlier, with Jenkins (23 September 2026), with a change to `app.py` ("Version 2" on the home page):

- The change went from `feature/app-version` to `dev`. Jenkins build #5 checked out that `dev` commit.
- Build #5 ran every stage: Flake8 and Bandit in parallel, Pytest, Docker build, push of `sammybaransi537/end-to-end-devops-project:5`, and the GitOps update.
- The pushed image can be pulled from Docker Hub, and the repository is public.
- Jenkins changed only the dev tag. Argo CD rolled out dev on its own with a new ReplicaSet, and all 5 dev pods became Ready.
- `GET /` in dev returns "Version 2". `GET /health` returned 200 in dev, qa and prd during and after the rollout.
- qa and prd stayed on tag 2 with the same pods.
- Argo CD tests: automatic sync, replica change from Git, self-heal after a manual `kubectl scale`, image rollout.

Not done: a prune test (deleting a manifest from Git).

## Screenshots to add

- GitHub Actions: run graph with all 5 jobs green
- GitHub Actions: secrets page (names only, values are hidden)
- Docker Hub: repository tags page
- GitHub: GitOps commit "Deploy end-to-end-devops-project:gha-N to hr/dev" by GitHub Actions
- Argo CD: the application `hr-dev-end-to-end-devops-project` Synced and Healthy
- Terminal: `kubectl get deploy,pods,svc,endpoints,ingress -n hr`
- Browser: <http://dev.devops.local:8080/health>
