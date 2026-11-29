FROM ubuntu:26.04 AS kubectl
ARG KUBECTL_VERSION=v1.37.3
RUN apt-get update && apt-get install --no-install-recommends -y ca-certificates curl
RUN set -eux; \
    ARCH=$(dpkg --print-architecture); \
    curl -fsSL "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/${ARCH}/kubectl" -o /usr/bin/kubectl; \
    curl -fsSL "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/${ARCH}/kubectl.sha256" -o /tmp/kubectl.sha256; \
    echo "$(cat /tmp/kubectl.sha256)  /usr/bin/kubectl" | sha256sum -c -; \
    chmod +x /usr/bin/kubectl

FROM ubuntu:26.04
RUN apt-get update && \
    apt-get install --no-install-recommends -y openssh-server zsh && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* /var/log/* /var/cache/debconf/*-old
COPY --from=kubectl /usr/bin/kubectl /usr/bin/kubectl
