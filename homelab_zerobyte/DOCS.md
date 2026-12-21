# Homelab Zerobyte

This app runs the [Zerobyte](https://github.com/nicotsx/zerobyte) agent on Home Assistant OS. The agent reads your Home Assistant folders and uses restic to send encrypted backups straight to your repository. You manage the schedule, retention and restores on your Zerobyte server.

## What is backed up

The app makes these folders available to Zerobyte, all read-only:

| Folder in Zerobyte | Content |
|---|---|
| `/quelle/homeassistant` | Home Assistant configuration: YAML files, dashboards, automations, `.storage` |
| `/quelle/addon_configs` | Public configuration folders of your apps |
| `/quelle/addons` | Local apps |
| `/quelle/ssl` | Certificates and keys |
| `/quelle/share` | Shared folder |
| `/quelle/media` | Media folder |

(`quelle` is German for "source".)

**Not included:** the private data folders of your apps. For example, the databases of the MariaDB app are not part of this backup.

> **Keep the built-in Home Assistant backup switched on.** You need it to rebuild a complete system, including app data. Use Homelab Zerobyte for frequent, small backups with a long history, and for getting single files back.

## Requirements

- Home Assistant OS on a 64-bit Intel/AMD machine (`amd64`). A Raspberry Pi or other ARM device is not supported.
- A Zerobyte **server**, not the desktop app, in the same release as this app. App version `0.47.0-3` contains agent `0.47.0`.
- `ENABLE_REMOTE_AGENTS=true` set on the Zerobyte server.
- An HTTPS address for the Zerobyte server that Home Assistant can reach. Its certificate can come from a public authority such as Let's Encrypt or from your own (see `ca_certificate`). Behind a reverse proxy, WebSocket forwarding must be allowed.
- A repository that Home Assistant can reach directly over the network, for example S3, a restic REST server or SFTP. Local and rclone repositories on the Zerobyte server do not work with remote agents.

The [Zerobyte guide to remote agents](https://github.com/nicotsx/zerobyte/blob/main/apps/docs/content/docs/guides/remote-agents.mdx) explains the server side.

## Installation

1. In Home Assistant, open the app store, choose **⋮ → Repositories** and add `https://github.com/fear/ha-apps`.
2. Install **Homelab Zerobyte**. The app is built on your device, which takes a few minutes.
3. In Zerobyte, open **Settings → Organization → Machines**, click **Connect machine** and enter a name. Copy the connection code. It works once and expires after 15 minutes.
4. In Home Assistant, open the app's **Configuration** tab, fill in the options and save:

   | Option | Value |
   |---|---|
   | `zerobyte_url` | Address of your Zerobyte server, for example `https://zerobyte.example.com` |
   | `enrollment_code` | The connection code from step 3 |
   | `ca_certificate` | Only for your own certificate authority: its root certificate in PEM format, including the `BEGIN` and `END` lines. Otherwise leave it empty. |

5. Start the app. In Zerobyte, the machine changes to **Online** and shows the allowed location **Home Assistant**.
6. Clear `enrollment_code` and save. The app has stored its own credential and no longer needs the code.

## Create the backup job

1. In Zerobyte, open **Sources**, create a source and choose **Another machine**. Select Home Assistant and the location **Home Assistant**.
2. Create a backup job with this source, your repository and a schedule.
3. **Switch off "Stay on one file system".** Each folder is mounted separately. With the option on, restic skips their contents and the backup is almost empty.
4. Add exclude patterns for anything you don't need:

   | Exclude | Why |
   |---|---|
   | `/quelle/homeassistant/home-assistant_v2.db*` | The default history database changes while it is being copied, so the copy may be unusable. The built-in backup covers it. |
   | `/quelle/media/<name>`, `/quelle/share/<name>` | Network storage added in Home Assistant appears here and would be backed up too. |

5. Run the job once by hand. Open the new snapshot and check that you can see files inside `/quelle/homeassistant`.

Snapshots always carry the host name `homeassistant`, even if you reinstall the app.

## Restore files

The app only has read access, so Zerobyte cannot write files back into Home Assistant. This is intentional: a mistake in Zerobyte cannot overwrite your configuration.

1. In Zerobyte, open the snapshot and select the files you need.
2. Download them, or restore them to a folder on the Zerobyte server.
3. Copy them to Home Assistant, for example with the Samba share or Studio Code Server app.
4. Restart Home Assistant if you replaced configuration files. Stop Home Assistant Core before you replace anything in `.storage`, because it may otherwise overwrite your files.

You can also read the repository with restic on any computer, without Zerobyte. You need the repository password for that, so keep a copy of it outside both Zerobyte and Home Assistant.

## Updates

The agent and the Zerobyte server must match. If the agent is too old, Zerobyte shows **Update required** and stops backups from this machine.

Before you update your Zerobyte server, check that this app is available for the same release. Then update both together, outside your backup window.

## Security

- **Certificates:** the app checks the certificates of your Zerobyte server and repository. It trusts public certificate authorities and the one you enter in `ca_certificate`. Enter only the root certificate there, never a private key.
- **Sensitive content:** your backups contain passwords, access tokens and private keys, for example from `secrets.yaml`, `.storage` and `ssl`. restic encrypts them, so protect the repository password.
- **Repository access:** the agent receives the repository credentials when a job runs. Use a separate repository and separate credentials for Home Assistant. An append-only restic REST server also protects existing backups if Home Assistant is ever compromised.
- **Verified downloads:** the Zerobyte agent and restic are pinned to fixed versions and checked by SHA-256 during the build.
- **Limited permissions:** the app has no host network, no privileged mode and no access to the Home Assistant or Supervisor API.

## Troubleshooting

Check the app's **Log** tab first.

| Problem | Solution |
|---|---|
| `zerobyte_url is missing` | Fill in `zerobyte_url` and restart the app. |
| `Not connected yet` | Enter a new connection code in `enrollment_code` and restart the app. |
| Connection code rejected | The code has expired or was already used. Get a new one under **Machines** in Zerobyte. |
| `unable to verify the first certificate` | Your server uses a certificate from your own authority. Enter its root certificate in `ca_certificate`. |
| `ca_certificate contains no PEM certificate` or `is not valid` | Copy the whole certificate again, including the `BEGIN` and `END` lines. |
| Machine stays offline | Check that your reverse proxy forwards WebSocket connections to `/api/v1/agents/connect`. |
| Backup is almost empty | Switch off **Stay on one file system** in the backup job. |
| **Update required** in Zerobyte | Update the app and the server to the same release. |
| You changed `zerobyte_url`, but nothing happens | The address is saved when the app connects. In Zerobyte, choose **Get connection command** for this machine and enter the new code in `enrollment_code`. |

## About

This is an independent community app. It is not affiliated with Zerobyte, restic or Home Assistant. Please report problems with the app in [this repository](https://github.com/fear/ha-apps/issues), and problems with Zerobyte itself in the [Zerobyte project](https://github.com/nicotsx/zerobyte/issues).
