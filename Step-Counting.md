### Step Counting on iPhone 5s ...

If you send a `reportSteps` command to the topic of an iOS device via MQTT, the device reports back the number of steps walked with the device within the last 24 hours ([[JSON]]).

```json
{"_type":"steps", "tst":1401963667, "steps":2904}
```

n.b.: Step counting is a hardware feature currently support by iPhone 5S only. Other devices will return 0 as the number of steps.

