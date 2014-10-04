OwnTracks (formerly _MQTTitude_) allows you to keep track of your own location. You can build your private location diary or share it with your family and friends. The software is open-source and uses open protocols for communication so you can be sure your data stays secure and private. Originally started because Google Latitude was discontinued in August 2013 it has since outgrown its original purpose and features. 

There are three components to OwnTracks. Please refer to the  [[getting started|Getting-started]] guide to learn how to set them up. 

### Broker
The [[MQTT broker|MQTTbroker]] is the service to which the app talks. You can set up your own or use an existing broker of a friend. The important thing to remember is that OwnTracks doesn't enforce a particular broker on you. You are free to choose where your data is stored.

### Smartphone app
The OwnTracks app that runs on your personal [[iOS]] or [[Android]] smartphone. Its task is to report locations to your broker. 

### Backend
The [[OwnTracks backend|Backend]]. The Backend is not a broker! It needs a broker to connect to. See [[getting started|Getting-started]]. 

### Community
There is a new [forum](https://groups.google.com/forum/#!forum/owntracks) for discussion about OwnTracks and location awareness in general on Google Groups. Please feel free to bring any questions or convesation relating to OwnTracks, its uses, development, and location awareness to the group.
