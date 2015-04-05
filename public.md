Warning: this is currently just an idea dump.

When apps launch the first time (i.e. they have never been configured) preconfigure with settings for our public broker, and inform user that such is the case. Configuration shall be populated with

* host
* port: 8883
* TLS: true
* basetopic: `public/`
* retain: false

At any time, user can opt-out from _public_ mode and configure as we've been allowing all the time.

This enables people to try out the OwnTracks apps without having to set up their own broker.
