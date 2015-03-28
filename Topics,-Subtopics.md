
## Proposed new

* `basetopic` for location publishes
* `../waypoints` for pub of shared waypoints (`_type`: `waypoint`) as [defined today](https://github.com/owntracks/owntracks/wiki/Waypoints)
* `../event` for waypoint events (`enter`, `leave`)
* `../cmd` as is, for commands

## Missing

* lwt ? keep as is with `_type`?
* beacons?