
## Proposed new

* `basetopic` for location publishes
* `../waypoint` for pub of shared waypoints (`_type`: `waypoint`) as [defined today](https://github.com/owntracks/owntracks/wiki/Waypoints)
* `../event` for `_type`:`transition` events
* `../cmd` as is, for commands

* transition message published to `../event`: `{"_type":"transition", "lat":xx.xxxx, "lon":xx.xxxx, "tst":xxxxxxx, "rad":xxx, "desc":"Home", "event":"enter"}`

Binarybucks: Would it be helpful to have the tst of the timestamp that triggered the transition so we can cross reference the event to the timestamp in the backend? If so, we could strip lat, lon, rad.

JPM: PUB type `transistion` to subtopic `event` looks strange; should we call it type `event` as well? I would leave lat, lon, rad in it; while tst would allow cross-ref, it's much easier for implementors if these elements are in the PUB (and they're not too many bytes)  

## Missing

* lwt ? keep as is with `_type`?
* beacons?