# Homelab Alloy

This app reads the Home Assistant OS journal and sends it to your Loki server with [Grafana Alloy](https://github.com/grafana/alloy). The journal contains the logs of Home Assistant Core, Supervisor, the operating system and all apps.

## Requirements

- Home Assistant OS on a 64-bit Intel/AMD machine (`amd64`).
- A Loki server that Home Assistant can reach. The app has no options for a login.

## Setup

1. Install the app. It is built on your device, which takes a few minutes.
2. Open the **Configuration** tab, fill in the options and save:

   | Option | Value |
   |---|---|
   | `loki_url` | Push address of your Loki server, for example `https://loki.example.com/loki/api/v1/push` |
   | `host_label` | Value of the `host` label in Loki, `ha` by default |
   | `journal_max_age` | How far back to read the journal at the first start, `12h` by default |
   | `ca_certificate` | Only for your own certificate authority: its root certificate in PEM format, including the `BEGIN` and `END` lines. Otherwise leave it empty. |

3. Start the app. In Grafana, the query `{host="ha"}` now shows the logs.

## Labels

| Label | Content |
|---|---|
| `host` | The value of `host_label` |
| `job` | Always `journal` |
| `container` | Container name, for example `homeassistant` or `addon_core_mosquitto` |
| `unit` | systemd unit |
| `ident` | Syslog identifier |
| `level` | Log level, read from the log line where possible |

## Security

- Logs can contain sensitive data. The app masks the webhook ID and the private path of the Home Assistant MCP apps. It does not mask anything else, so protect access to your Loki server.
- The app checks the certificate of your Loki server. It trusts public certificate authorities and the one you enter in `ca_certificate`. Enter only the root certificate there, never a private key.
- The Alloy web interface is only reachable inside the container, and usage reporting is off.

## Troubleshooting

| Problem | Solution |
|---|---|
| `loki_url is missing` | Fill in `loki_url` and restart the app. |
| No logs arrive in Loki | Check `loki_url`. If your server uses a certificate from your own authority, enter its root certificate in `ca_certificate`. The app log may not show a connection error right away. |
| `ca_certificate contains no PEM certificate` or `is not valid` | Copy the whole certificate again, including the `BEGIN` and `END` lines. |

## About

Based on [ecohash-co/ha-addon-alloy](https://github.com/ecohash-co/ha-addon-alloy) (MIT). This is an independent community app and is not affiliated with Grafana Labs or Home Assistant. Please report problems in [this repository](https://github.com/fear/ha-apps/issues).
