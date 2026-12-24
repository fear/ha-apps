# Changelog

## 0.47.1-1

- Updated the Zerobyte agent to 0.47.1 (matches Zerobyte server 0.47.1).

## 0.47.0-3

- **Action needed if your server uses your own certificate authority:** the image no longer contains a private root certificate. Enter yours in the new option `ca_certificate`.
- Renamed the option `anmeldecode` to `enrollment_code`. Apps that are already connected stay connected.
- Option names, descriptions and log messages are now in English, with a German translation of the options.
- Added the MIT license.

## 0.47.0-2

- Snapshots now always use the host name `homeassistant`.

## 0.47.0-1

- Updated the Zerobyte agent to 0.47.0. It requires a Zerobyte server of the same release.
