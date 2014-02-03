### `m2s`

[m2s](https://github.com/binarybucks/mqttitude/tree/master/contrib/m2s) subscribes to a configured MQTT topic (default: `mqttitude/+/+`), extracts the [[JSON payload|JSON]] from received messages, optionally looks up weather and reverse-geo and other data via plugins for the reported `lat` and `lon`, and stores the result. Storage is pluggable and we provide a default MySQL storage plugin.

### `gpxexporter`

The `gpxexporter` utility is part of [m2s](https://github.com/binarybucks/mqttitude/tree/master/contrib/m2s). It exports data contained in the back-end database to files in GPX format.

### `generate-CA.sh`

[generate-CA.sh](https://github.com/binarybucks/mqttitude/tree/master/tools/TLS) is a utility we created to ease the pain in generating a certificate/key pair for your MQTTitude broker and app.
