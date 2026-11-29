FROM jenkins/inbound-agent:3385.vf1123fb_515da_-1

USER root

COPY ZscalerRootCA.pem /usr/local/share/ca-certificates/ZscalerRootCA.crt

RUN update-ca-certificates \
    && apt-get update \
    && apt-get install -y --no-install-recommends \
       python3 \
       python3-pip \
       python3-venv \
       docker-cli \
       curl \
    && rm -rf /var/lib/apt/lists/*

# Helm: CI renders the chart with "helm template" into the GitOps repository
ARG HELM_VERSION=v3.16.3
RUN curl -fsSL https://get.helm.sh/helm-${HELM_VERSION}-linux-amd64.tar.gz \
    | tar -xz -C /tmp \
    && mv /tmp/linux-amd64/helm /usr/local/bin/helm \
    && rm -rf /tmp/linux-amd64 \
    && helm version

# Let the jenkins user use the host Docker socket (group id 1001 on this machine)
RUN groupadd --gid 1001 docker \
    && usermod -aG docker jenkins

USER jenkins
