# Homelab apps for Home Assistant

Two small Home Assistant apps (formerly add-ons) for people who run their own backup and logging servers.

[![Add this repository to your Home Assistant instance.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Ffear%2Fha-apps)

| App | What it does |
|---|---|
| [Homelab Zerobyte](homelab_zerobyte/DOCS.md) | Backs up your Home Assistant folders with restic, managed from your own [Zerobyte](https://github.com/nicotsx/zerobyte) server |
| [Homelab Alloy](#homelab-alloy) | Sends the Home Assistant OS journal to your own Loki server with Grafana Alloy |

Both apps need Home Assistant OS on a 64-bit Intel/AMD machine (`amd64`). They are built on your device during installation, so installing takes a few minutes and needs internet access.

> **Before you install:** both images currently include the maintainer's private root certificate and trust it for TLS connections. Read [Security](homelab_zerobyte/DOCS.md#security) first.

## Homelab Zerobyte

Zerobyte is a self-hosted web interface for restic backups. This app connects Home Assistant to it, so your smart home appears in Zerobyte next to your other machines, with the same schedules, retention rules and encrypted repositories.

```mermaid
flowchart LR
  subgraph HA[Home Assistant OS]
    F[Config, app configs, SSL, share, media] -- read-only --> A[Homelab Zerobyte app]
  end
  A <-- schedules and status --> Z[Zerobyte server]
  A -- encrypted restic backup --> R[(Your repository)]
```

- **Read-only:** the app cannot change or delete your Home Assistant files.
- **Single files, many versions:** get back one dashboard or YAML file from last Tuesday without restoring a whole backup.
- **Small daily backups:** restic only stores what changed.
- **No open ports:** the app connects out to your Zerobyte server.

It works alongside the built-in Home Assistant backup and does not replace it. The [documentation](homelab_zerobyte/DOCS.md) explains the setup, what is and isn't backed up, and how to restore.

## Homelab Alloy

Sends the Home Assistant OS journal (Core, Supervisor and all apps) to Loki with Grafana Alloy. You can choose the `host` label. The Alloy version is pinned and verified by SHA-256, and its web interface is only reachable inside the container.

Based on [ecohash-co/ha-addon-alloy](https://github.com/ecohash-co/ha-addon-alloy) (MIT, see [LICENSE.ecohash](homelab_alloy/LICENSE.ecohash)).

## Maintenance

- **Alloy:** change `ALLOY_VERSION` and `ALLOY_SHA256` (from the release's `SHA256SUMS`) in the Dockerfile and raise `version` in `homelab_alloy/config.yaml`.
- **Zerobyte:** change the agent and restic versions and checksums in the Dockerfile and raise `version` in `homelab_zerobyte/config.yaml`. Update the agent and the Zerobyte server together.
- `RESTIC_HOSTNAME` stays `homeassistant`, so snapshots keep the same host name.
- Never commit addresses or secrets. They belong in the app options.

These are independent community apps. They are not affiliated with Zerobyte, restic, Grafana Labs or Home Assistant.
