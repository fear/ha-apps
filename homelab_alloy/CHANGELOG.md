# Changelog

## 1.21.3-5

- **Action needed if your server uses your own certificate authority:** the image no longer contains a private root certificate. Enter yours in the new option `ca_certificate`.
- **Check `loki_url`:** it no longer has a default value.
- Renamed the option `journal_max_alter` to `journal_max_age`. If you changed the value, set it again.
- Option names, descriptions and log messages are now in English, with a German translation of the options.
- Added the MIT license.
