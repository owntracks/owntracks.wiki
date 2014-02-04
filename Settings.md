
Here's a list of settings currently used by the [[Android]] and [[iOS]] OwnTracks apps.

| Setting                                   |  iOS   | Android | Example | Meaning |
| ----------------------------------------- | :----: | :-----: | :------ | ------- |
| Hostname                                  |   Y    |   Y     | `example.org` | The hostname or IP address of the [[MQTT broker|MQTTbroker]]. |
| Port                                      |   Y    |   Y     | `8883` | The TCP port number of the [[MQTT broker|MQTTbroker]]. |
| Publish topic                             |   Y    |   Y     | `owntracks/user/device` | Topic branch to which devices will publish location. |
| Subscribe topic                           |   Y    |   Y     | `owntracks/#` | Topic branch on which apps will listen for publishes from other devices. |
| Client-ID     c                           |   Y    |   Y     | `$username/$device` | MQTT client identifier; must be unique per broker. |


Note, the [[iOS]] app can also be provisioned with what we call a [[remote configuration|RemoteConfig]].



