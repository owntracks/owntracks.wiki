### `m2s`

[m2s](https://github.com/owntracks/backend/tree/master/m2s) subscribes to a configured MQTT topic (default: `owntracks/+/+`), extracts the [[JSON payload|JSON]] from received messages, optionally looks up weather and reverse-geo and other data via plugins for the reported `lat` and `lon`, and stores the result. Storage is pluggable and we provide a default MySQL storage plugin.

### `gpxexporter`

The `gpxexporter` utility is part of [m2s](https://github.com/owntracks/backend/tree/master/m2s). It exports data contained in the back-end database to files in GPX format.

### `generate-CA.sh`

[generate-CA.sh](https://github.com/owntracks/tools/tree/master/TLS) is a utility we created to ease the pain in generating a certificate/key pair for your OwnTracks broker and app.
