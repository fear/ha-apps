ARG BUILD_FROM
FROM ${BUILD_FROM}

RUN apt-get update && apt-get install -y --no-install-recommends curl jq unzip ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Alloy is pinned and checked by SHA-256 (value from the release's SHA256SUMS)
ARG ALLOY_VERSION=1.21.3
ARG ALLOY_SHA256=50d23af2d0f98c00beac6ce9a365693e60f87fb76b6cad6fe1d161e80588af6d
RUN set -eux; \
    curl -fsSL "https://github.com/grafana/alloy/releases/download/v${ALLOY_VERSION}/alloy-linux-amd64.zip" -o /tmp/alloy.zip; \
    echo "${ALLOY_SHA256}  /tmp/alloy.zip" | sha256sum -c -; \
    unzip /tmp/alloy.zip -d /tmp/alloy; \
    install -m 0755 /tmp/alloy/alloy-linux-amd64 /usr/bin/alloy; \
    rm -rf /tmp/alloy.zip /tmp/alloy

COPY rootfs /
