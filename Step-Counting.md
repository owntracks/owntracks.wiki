### Step Counting on iPhone 5s ...

If you send a `reportSteps` command to the topic of an iOS device via MQTT, the device reports back the number of steps walked with the device within the specified time period ([[JSON]]). If no time period is explicitly given, the number of steps starting today at 00:00 until the actual time are reported.

```json
{"_type":"steps","tst":1400455130,"steps":1234,"from":1400455130,"to":1400458000}
```

n.b.: Step counting is a hardware feature currently supported by iPhone 5S, iPhone 6 & iPhone 6 plus only. Other devices will return -1 as the number of steps.

