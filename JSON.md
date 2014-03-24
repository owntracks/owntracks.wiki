OwnTracks publishes its message payloads in [JSON](http://www.json.org) format. The different payload types are identified by a `_type` element. Depending on the app platform, different payload types are supported. 

| `_type`                                   |  iOS   | Android |
| ----------------------------------------- | :----: | :-----: |
| `location`                                |   Y    |   Y     |
| `lwt`                                     |   Y    |   Y     |
| `deviceToken`                             |   Y    |   N     |
| `waypoint`                                |   Y    |   Y     |


### `_type=location`

This location object describes the location of the device that published it.

```json
{
    "_type" : "location",        
    "lat"   : "x.xxxxxx",       
    "lon"   : "y.yyyyyy",        
    "tst"   : "1376715317",      
    "acc"   : "75",              
    "batt"  : "nnn",              
    "desc"  : "sssss",		
    "event" : "sssss",		
    "rad"   : "nnn",		 
}
```

* `lat` is latitude as decimal, represented as a string
* `lon` is longitude as decimal, represented as a string
* `tst` is a UNIX [epoch timestamp](http://en.wikipedia.org/wiki/Unix_time)
* `acc` is accuracy of the reported location in meters without unit. 
* `batt` is the device's battery level in percent
* `desc` is the description of a [[waypoint|Waypoints]] 
* `event` is one of `"enter"` or `"leave"` and tells if the app is entering or leaving a geofence 
* `rad` is the radius in meters around around the geo-fence when entering/leaving a geofence

### `_type=lwt`

A _last will and testament_ is published automatically by the MQTT broker when it looses contact with the app. This typically looks like this:

```json
{
    "_type":"lwt",
    "tst":"1380738247"
}
```

The timestamp is the Unix epoch time at which the app first connected (and *not* the time at which the LWT was published).

### `_type=deviceToken`

The iOS app sends out a `deviceToken` object at initial connection to the broker. This is a device-unique token which can be used to notify the app via Apple's notification system. Note that this is experimental only and currently cannot be used!

```json
{
    "_type": "deviceToken", 
    "dev": "<abcded29 3f745ea9 c5f431a1 19a1b25c 53c85415 5a0a87c1 409aa683 410c3c3b>", 
    "tst": "1383818459"
}
```

### `_type=waypoint`

Waypoints denote a specific geographical location that you want to keep track of. 

```json
{
    "_type" : "waypoint",
    "desc"  : "Free text entered on device",
    "lat"   : "x.xxxxxx",       
    "lon"   : "y.yyyyyy",        
    "rad"   : "xxx",
    "tst"   : "nnnnn"
}
```

Note that the timestamp (`tst`) is the timestamp of waypoint _creation_ even if it was subsequently modified by the user. (See [[waypoints|Waypoints]].)

### `_type=configuration`
This section is under construction and subject to change
```json
{
    "_type": "configuration",
    "deviceid": "phone",
    "clientid": "jane-phone",
    "subTopic": "owntracks/#",
    "pubTopicBase": "owntracks/jane/phone",
    "host": "broker.my.net",
    "username": "jane",
    "password": "secr3t",
    "will": "lwt",
    "willTopic": "",
    "subQos": "1",
    "pubQos": "2",
    "port": "8883",
    "keepalive": "60",
    "willQos": "1",
    "pubRetain": "1",
    "tls": "1",
    "tlsCrtPath" : "/foo/bar",
    "auth": "1",
    "cleanSession": "0",
    "willRetain": "0",
    "locatorDisplacement": "200",
    "locatorInterval": "180",
    "monitoring": "1", // iOS only
    "connectionAdvancedMode" : "0",
    "pubIncludeBattery" : "0",
    "sub" : "0", // subscription enabled for contacts
    "pub" : "0" // auto publish
    "updateAdressBook" : "0",
    "notification" : "0", // Show notiications
    "notificationLocation" : "0", // Show last reported location in notification
    "notificationGeocoder" : "0", // Resolve location in notification to adress
    "notificationTickerOnPublish" : "0", // Show a ticker on successfull publishes
    "notificationTickerOnGeofenceTransition" : "0", // Show a ticker when the devices enters or leaves a geofence
    "waypoints" : [
                    { "_type" : "waypoint", "lat": "nn.nnn", "lon": "nn.nnn", "rad": "nnn", "shared": "1", "desc" : "blabla", "transition": "1"}, // transitions: 1 = enter, 2 = leave, 3 = enter & leave
                    { "_type" : "waypoint", "lat": "nn.nnn", "lon": "nn.nnn", "rad": "nnn", "shared": "0", "desc" : "blabla", "transition": "2"}
                  ]
}


