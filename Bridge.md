In order to profit from the [[Friends and Family|Friends]] feature in
MQTTitude, all contacts you want to be able to track on your your device must
share a broker, but that can be difficult if both you and your friend
(henceforce "Jane" in the examples that follow) also use your brokers for other
purposes.

[Mosquitto][mosquitto] (and some other [MQTT] brokers) have a feature called bridging
which basically lets you connect two (or more) brokers together.

Let's assume that you and Jane want to see each other's location updates while
maintaining a connection from your devices to your respective MQTT brokers at
home.

![](https://raw.github.com/wiki/owntracks/owntracks/assets/bridge/mosquitto-bridge-mqttitude.png)

It's actually quite easy to set up. In this example, we'll assume the following:

* Your broker will initiate a connection to Jane's broker
* You'll be using [[TLS]] to protect credentials and data in transit
* Jane has given you (e.g. via e-mail) a copy of her TLS CA certificate
* Jane has set up an ACL on her [Mosquitto] broker to ensure you have access only to her MQTTitude location data and nothing else.
* Jane has a username and password for your broker to use when connecting to her broker, and she's given you both.
* Jane has a device called `nexus7` and she publishes location updates to _her_ broker at `mqttitude/jane/nexus7`.
* You have an iPhone and want to share your location data with Jane. You publish (on your broker) to `mqttitude/john/iphone`.

Here's what you configure _on your broker_'s `mosquitto.conf`:

```
# Bridge to Jane
connection br-me-to-jane
bridge_cafile /etc/mosquitto/jane/JANE-MQTTitude-ca.crt
bridge_tls_version tlsv1
bridge_insecure false
address jane.example.org:8883
cleansession false
clientid br-john-jane
start_type automatic
username john
password s3cr1t
notifications false
try_private true
topic nexus7 in 2 mqttitude/jane/ mqttitude/jane/
topic iphone out 2 mqttitude/john/ mqttitude/john/
```

These last two lines define which topic branches will be published (`out`) and
which will be subscribed to (`in`). There are a lot of things you can tweak in
this configuration, but this is something you can use to get started with.

When your device publishes location data to your broker, it will publish the single topic `mqttitude/john/iphone` to Jane's broker. Conversely, as your broker is now subscribed to Jane's at `mqttitude/jane/nexus7`, it will receive Jane's location data and re-publish that to your connected device.

Consult the manual page for
[mosquitto.conf](http://mosquitto.org/man/mosquitto-conf-5.html) for more
details.


  [MQTT]: http://mqtt.org
  [mosquitto]: http://mosquitto.org
