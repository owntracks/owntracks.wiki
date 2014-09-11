### Pedometer (step counting)

OwnTracks on the iPhone 5S has support for the built-in pedometer, which can
be queried by sending a specially formatted command to the device via MQTT.

We've had good experience publishing a QoS=2 message which will be picked up
some time later by the phone, whereapon it then publishes the steps walked
during that particular day. (See also [JSON](JSON.md).)

We use the following small program to issue the JSON needed to request the
steps for the time-frame of this particular day (or the day before, etc.)

```python
#!/usr/bin/env python

import datetime
import time
import json
import sys

days = -1 # yesterday
days = 0  # only 0 or negative values make sense

def unix_epoch(t, delta):
    dt = t + delta

    # print dt
    return int(time.mktime(dt.timetuple()))

now = datetime.datetime.today()

f = now.replace(now.year, now.month, now.day, 0, 0, 1, 0)
t = now.replace(now.year, now.month, now.day, 23, 59, 59, 0)

delta = datetime.timedelta(days=days)


payload = {
        '_type' : 'cmd',
        'action' : 'reportSteps',
        'from'  : unix_epoch(f, delta),
        'to'    : unix_epoch(t, delta),
}
print json.dumps(payload)
```

In the evening, a _cron_ entry sends that off to our broker which will, eventually,
deliver the message to the the phone.

```
50 22 * * * /usr/local/bin/reportsteps | mosquitto_pub -q 2 -t owntracks/jpm/5s/cmd -l
```
