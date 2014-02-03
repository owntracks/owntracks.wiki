Some of the terms we use can be a little confusing at times, so here's a list of terms you should be familiar with.

* `MQTT`: MQTT is a lightweight publish-subscribe message-bus over which messages can be exchanged between several clients. 

* `broker`: This is a server that enables the communication between clients. The broker is responsible for distributing messages to interested clients based on the topic of a message. 

* `publish`: The act of sending a message to a broker. 

* `topic` : Each message that is published by a client is send to a specific topic on the broker. Clients can opt to receive only certain or all messages depending on which topic they subscribe. 

* `subscribe`: Clients can specify to receive messages that are published to specific topics by subscribing to them. A client that is subscribed to the topic foo/bar will, for example, not receive a message that is published to foo/baz. 

* `QoS` or _Quality of Service_, specifies how the app should attempt to publish to an MQTT broker.

    * QoS=0. The message is delivered at most once, or it is not delivered at all. Its delivery across the network is not acknowledged.
    * QoS=1. The message is always delivered at least once. If the sender does not receive an acknowledgment, the message is sent again with the DUP flag set until an acknowledgment is received. As a result receiver can be sent the same message multiple times, and might process it multiple times.
    * QoS=2. The message is always delivered exactly once. This is the safest but slowest method of transfer.

* `Retain` means that the MQTT broker will attempt to store a published message
  on a particular topic. A client will receive the stored message once it subscribes to a topic to which a retained message was published previously.

* `Reverse geocoding` is the act of looking up the address for a coordinate.

* `Geofence` is an area around a particular coordinate. Geofences will trigger certain actions once the device enters the setup area. 
