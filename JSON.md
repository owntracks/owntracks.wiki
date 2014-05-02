OwnTracks publishes its message payloads in [JSON](http://www.json.org) format. The different payload types are identified by a `_type` element. Depending on the app platform, different payload types are supported. 

| `_type`                                   |  iOS   | Android |
| ----------------------------------------- | :----: | :-----: |
| `location`                                |   Y    |   Y     |
| `lwt`                                     |   Y    |   Y     |
| `deviceToken`                             |   Y    |   N     |
| `waypoint`                                |   Y    |   Y     |
| `waypoints`                               |   Y    |   Y     |
| `beacon`                                  |   Y    |   N     |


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
    "_type"  : "waypoint",
    "desc"   : "Free text entered on device",
    "lat"    : "x.xxxxxx",       
    "lon"    : "y.yyyyyy",        
    "rad"    : "xxx",
    "tst"    : "nnnnn",
    "shared" : "1" ,                           "comment" : "location messages of shared waypoints will contain a desc and event attribute. Not shared ones will only contain an event attribute"
}
```

Note that the timestamp (`tst`) is the timestamp of waypoint _creation_ even if it was subsequently modified by the user. (See [[waypoints|Waypoints]].)

### `_type=configuration`
The device configuration can be imported and exported as JSON. The exported configuration can contain an array of waypoints that are defined on the device. 

```json
{
    "_type": "configuration",
    "deviceid": "phone",
    "clientid": "jane-phone",
    "subTopic": "owntracks/#",                 "comment": "was 'subscription' in IOS pre 6.2",
    "pubTopicBase": "owntracks/jane/phone",    "comment": "was 'topic' in IOS pre 6.2",
    "host": "broker.my.net",
    "username": "jane",                        "comment": "was 'user' in IOS pre 6.2",
    "password": "secr3t",                      "comment": "was 'pass' in IOS pre 6.2",
                                               "comment": "will defined in '_type=lwt'",
    "willTopic": "",                           "comment": "was 'willtopic' in IOS pre 6.2",
    "subQos": "1",                             "comment": "was 'subscriptionqos' in IOS pre 6.2",
    "pubQos": "2",                             "comment": "was 'qos' in IOS pre 6.2",
    "pubInterval" : "30",
    "port": "8883",
    "keepalive": "60",
    "willQos": "1",                            "comment": "was 'willqos' in IOS pre 6.2",
    "pubRetain": "1",                          "comment": "was 'retain' in IOS pre 6.2",
    "tls": "1",
    "tlsCrtPath" : "/foo/bar",                 "comment": "not in IOS",
    "auth": "1",
    "cleanSession": "0",                       "comment": "was 'clean' in IOS pre 6.2",
    "willRetain": "0",                         "comment": "was 'willretain' in IOS pre 6.2",
    "locatorDisplacement": "200",              "comment": "was 'mindist' in IOS pre 6.2",
    "locatorInterval": "180",                  "comment": "was 'mintime' in IOS pre 6.2",
    "locatorAccuracyBackground" : "2",          "comment": "0 == high power, 1 == balanced power, 2 == low power, 3 == no power",
    "locatorAccuracyForeground" : "0",          "comment": "0 == high power, 1 == balanced power, 2 == low power, 3 == no power",
    "monitoring": "1",                         "comment": "IOS only",
    "ranging": "",                             "comment": "IOS only",
    "positions": "50",                         "comment": "IOS only, number of positions to keep and display",
    "connectionAdvancedMode" : "0",            "comment": "Android only",
    "autostartOnBoot" : "0",                    "comment": "Android only", 
    "pubIncludeBattery" : "0",                 "comment": "Android only, in IOS alway on",
    "sub" : "0",                               "comment": "Android only, subscription enabled for contacts, in IOS always subscribed",
    "pub" : "0",                               "comment": "Android only, auto publish, in IOS controlled by 'monitoring'",
    "updateAddressBook" : "0",                 "comment": "was 'ab' in IOS pre 6.2",
    "notification" : "0",                      "comment": "Android only, show notifications",
    "notificationLocation" : "0",              "comment": "Android only, show last reported location in notification, off in IOS",
    "notificationGeocoder" : "0",              "comment": "Android only, resolve location in notification to address, in IOS only resolved when in show details",
    "notificationTickerOnPublish" : "0",       "comment": "Android only, show a ticker on successful publishes, always off in IOS", 
    "notificationTickerOnGeofenceTransition" : "0", "comment": "Android only, show a ticker when the devices enters or leaves a geofence, always on in IOS", 
    "remoteCommandReportLocation" : "0", "comment" : "Android only, respond to reportLocation remote command",
    "remoteCommandDump" : "0", "comment" : "Android only, respond to dump remote command",
    "cmd" : "0", "comment" : "IOS only, respond to remote commands",
    "remoteConfiguration" : "0", "comment" : "Android only, respond to remote configuration messages",
    "waypoints" : [
                    { "_type" : "waypoint",
                      "tst": "nnnnnnnnnn",          "comment": "timestamp, is unique key for storage",
                      "lat": "nn.nnn",
                      "lon": "nn.nnn",
                      "rad": "nnn",
                      "shared": "1",                "comment": "Android only, in IOS always shared",
                      "desc" : "blabla",
                      "transition": "1",            "comment": "Android only, transitions: 1 = enter, 2 = leave, 3 = enter & leave, in IOS always enter & leave"
                    }, 
                    { "_type" : "waypoint",
                      "tst": "nnnnnnnnnn",
                      "lat": "nn.nnn",
                      "lon": "nn.nnn",
                      "rad": "nnn",
                      "shared": "0",
                      "desc" : "blabla",
                      "transition": "2"
                    }
                  ]
}
```

### `_type=waypoints`
```json
{
    "_type": "waypoints",
    "waypoints" : [
                    { "_type" : "waypoint",
                      "tst": "nnnnnnnnnn",          "comment": "timestamp, is unique key for storage",
                      "lat": "nn.nnn",
                      "lon": "nn.nnn",
                      "rad": "nnn",
                      "shared": "1",                "comment": "Android only, in IOS always shared",
                      "desc" : "blabla",
                      "transition": "1",            "comment": "Android only, transitions: 1 = enter, 2 = leave, 3 = enter & leave, in IOS always enter & leave"
                    }, 
                    { "_type" : "waypoint",
                      "tst": "nnnnnnnnnn",
                      "lat": "nn.nnn",
                      "lon": "nn.nnn",
                      "rad": "nnn",
                      "shared": "0",
                      "desc" : "blabla",
                      "transition": "2"
                    }
                  ]
}
```

### `_type=beacon`
```json
{
        "_type":"beacon",
        "uuid":"CA271EAE-5FA8-4E80-8F08-2A302A95A959",
        "major":1,
        "minor":1,
        "tst":"1399028969",
        "acc":6,     "comment":"The accuracy of the proximity value, measured in meters from thebeacon.",
        "rssi":-74,  "comment":"The received signal strength of the beacon, measured in decibels.
                                The theoretical relationship between RSSI and distance is something like
                                this: RSSI[dbm] = −(10n log10(d) − A) where d is the distance and A is
                                the offset which is the measured RSSI 1 meter point away from the
                                Bluetooth Low Energy device.",
        "prox":0,    "comment":"The relative distance to the beacon
	                        0 = The proximity of the beacon could not be determined.
	                        1 = The beacon is in the user’s immediate vicinity.
	                        2 = The beacon is relatively close to the user.
	                        3 = The beacon is far away."
}
```
