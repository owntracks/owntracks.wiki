
## Proposed new

* `basetopic` for location publishes
* `../waypoint` for pub of shared waypoints (`_type`: `waypoint`) as [defined today](https://github.com/owntracks/owntracks/wiki/Waypoints)
* `../event` for `_type`:`transition` events
* `../cmd` as is, for commands

* transition message published to `../event`: `{"_type":"transition", "lat":xx.xxxx, "lon":xx.xxxx, "tst":xxxxxxx, "rad":xxx, "desc":"Home", "event":"enter"}`

Binarybucks: Would it be helpful to have the tst of the timestamp that triggered the transition so we can cross reference the event to the timestamp in the backend? If so, we could strip lat, lon, rad.  

## Missing

* lwt ? keep as is with `_type`?
* beacons?