Do you want to prepare your waypoints at home and load to your device?

Here's what you can do with OwnTracks for [[iOS]]:

* Create a configuration file in JSON with an `.otrw` suffix (for OwnTracks Configuration). (The legacy `.mqtw` suffix is also supported.)
* Send the file to the device via email, http, dropbox, ... you name it.
* Open the file on the device with OwnTracks

Here is a sample waypoints file which follows the settings as explained
above. Boolean values are represented as `0` (false) or `1` (true).  The `_type`
entry is mandatory, all other entries are optional; they are replaced by built-in
defaults if not specified.

```json
{
    "_type": "configuration",
    "deviceid": "phone",
    "clientid": "jane-phone",
    "subscription": "owntracks/#",
    "topic": "owntracks/jane/phone",
    "host": "broker.my.net",
    "user": "jane",
    "pass": "secr3t",
    "will": "lwt",
    "willtopic": "",
    "subscriptionqos": "1",
    "qos": "2",
    "port": "8883",
    "keepalive": "60",
    "willqos": "1",
    "retain": "1",
    "tls": "1",
    "auth": "1",
    "clean": "0",
    "willretain": "0",
    "mindist": "200",
    "mintime": "180",
    "monitoring": "1",
    "ab": "0"
}
```