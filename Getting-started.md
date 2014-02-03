MQTTitude requires a so-called [[MQTT broker|MQTTbroker]], and as such it isn't
quite plug-and-play. The app publishes your [[location information|Location]] to a broker from
which you can further process that location data, for example, by storing it in a 
database to keep track of your movements. (For a bit of background on how this started,
look at [this post][3].)

It helps greatly if you know some of the [[terminology|Terminology]] we use.

Basically you'll have to complete the following steps to use MQTTitude:

1. Acquire access to an [[MQTT broker|MQTTbroker]].
2. Install the MQTTitude app, on [[iOS]], [[Android]], or both.
3. Optionally add [[TLS]], which we strongly recommend you do.

So you've got the app running, and you've confirmed that it is publishing your
device's location to the broker. Now what?

As each location publish arrives at the broker, it is published to all
subscribers on the *same* broker, but it isn't otherwise stored. What you now
probably want is to have those locations stored nicely. We suggest you use the
[[MQTTitude back-end|Backend]] for doing that.

If you want to share location data with friends who use a second broker, why not [[try and bridge these together|Bridge]]?

  [MQTT]: http://mqtt.org
  [1]: http://mqtt.org/wiki/doku.php/public_brokers
  [2]: http://jpmens.net/2013/09/01/installing-mosquitto-on-a-raspberry-pi/
  [3]: http://jpmens.net/2013/08/14/latitude-longitude-mqttitude/
  [mosquitto]: http://mosquitto.org
  [4]: https://github.com/binarybucks/mqttitude/blob/master/docs/Starting/iphone/Getting-Started.md
