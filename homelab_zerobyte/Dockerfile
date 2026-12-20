ARG BUILD_FROM
FROM ${BUILD_FROM}

RUN apt-get update && apt-get install -y --no-install-recommends curl jq bzip2 ca-certificates openssh-client \
    && rm -rf /var/lib/apt/lists/*

# Agent und restic fest auf eine Version, Download per SHA256 geprüft (Werte aus den Releases)
ARG AGENT_VERSION=0.47.0
ARG AGENT_SHA256=57d6966ae6f4b3c88611cda7259e40c8b763e13dd6e288f046d54549f149a5bb
ARG RESTIC_VERSION=0.20.0
ARG RESTIC_SHA256=0ccd9fa7885074a24603b051e01bf9bd8b5e45d6a1791e9d9887e9e9372107f7
RUN set -eux; \
    curl -fsSL "https://github.com/nicotsx/zerobyte/releases/download/v${AGENT_VERSION}/zerobyte-agent-linux-x64" -o /usr/local/bin/zerobyte-agent; \
    echo "${AGENT_SHA256}  /usr/local/bin/zerobyte-agent" | sha256sum -c -; \
    curl -fsSL "https://github.com/restic/restic/releases/download/v${RESTIC_VERSION}/restic_${RESTIC_VERSION}_linux_amd64.bz2" -o /tmp/restic.bz2; \
    echo "${RESTIC_SHA256}  /tmp/restic.bz2" | sha256sum -c -; \
    bzip2 -dc /tmp/restic.bz2 > /usr/local/bin/restic; \
    chmod 755 /usr/local/bin/zerobyte-agent /usr/local/bin/restic; \
    apt-get purge -y bzip2 && apt-get autoremove -y

# Root der step-ca (öffentlich), damit Agent und restic dem eigenen Server vertrauen
COPY homelab-root-ca.crt /usr/local/share/ca-certificates/homelab-root-ca.crt
RUN update-ca-certificates
ENV NODE_EXTRA_CA_CERTS=/usr/local/share/ca-certificates/homelab-root-ca.crt RESTIC_CACHE_DIR=/data/cache

COPY rootfs /
