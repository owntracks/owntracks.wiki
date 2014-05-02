After [downloading and installing the iPhone
app](https://itunes.apple.com/en/app/mqttitude/id692424691?mt=8), resist the
temptation to launch it. Instead, go to your device's _Settings_, and locate
_OwnTracks.  Click on that.

![](https://raw.github.com/wiki/owntracks/owntracks/assets/iphone/b-02.jpg)

You're now in the settings panel for OwnTracks, and there are some things
you have to change. (See [[general settings|Settings]] for additional information.)

![](https://raw.github.com/wiki/owntracks/owntracks/assets/iphone/b-03.jpg)

1. _DeviceID_ is a short name you'll give your device. Good examples could be `iphone`, `myphone`, or `xyzz90`.
2. _Host_ is the host name or IP address of your MQTT broker. (The port defaults to 8883 because we default to using TLS.)
3. _UserID_ is your username on the broker. Even if your broker doesn't enforce authentication, you _must set a UserID_.
4. _Password_ is the password for _UserID_.

For example, I've set the following:

![](https://raw.github.com/wiki/owntracks/owntracks/assets/iphone/b-04.jpg)

Now launch OwnTracks.

![](https://raw.github.com/wiki/owntracks/owntracks/assets/iphone/b-09.jpg)

The first time you launch the app, you'll be asked to confirm that the app
wants to use your location. You'll also be asked whether it may access your
contacts data, which you should allow. (If you change your mind later, _Privacy_ in
_General settings_ allows you to disable the feature.)

![](https://raw.github.com/wiki/owntracks/owntracks/assets/iphone/b-01.jpg)


You'll then see the app's main screen, and the connection to the [[MQTT
broker|MQTTbroker]] is attempted.

![](https://raw.github.com/wiki/owntracks/owntracks/assets/iphone/b-08.jpg)

Verify the _Effective Settings_ by a click on _Status_. This shows you the URL
the app is using, and importantly, the _DeviceID_ and _Topic_ it's using. By
default the _base topic_  is constructed from the constant `owntracks`, your _userid_,
and  your _deviceid_.

![](https://raw.github.com/wiki/owntracks/owntracks/assets/iphone/b-05.jpg)

### Follow your broker

At this time you should check that the MQTT broker is actually receiving location messages. (See [[MQTT broker|MQTTbroker]] on how to do this.)

### Main screen

Let's look at the main screen for a moment:

![](https://raw.github.com/wiki/owntracks/owntracks/assets/iphone/b-06.jpg)

The icons on the bottom row are as follows:

1. Map Follow Mode:
  - outlined arrow - map does not follow user's location (indicated by blue spot)
  - filled arrow - map does follow the current location
  - upward pointing arrow - map does follow the current location and heading
  - friends symbol - map zooms out to show the positions of all friends
2. Type of map display (map, satellite or hybrid).
3. The "Pin". Tapping this will deliver your current position to the MQTT broker immediately.
4. Mode: filled circle is automatic, empty cirle is manual, car is move-mode.
5. Beacon: iBeacon indicator
   - RED = inside iBeacon region
   - BLUE = not within an iBeacon region
   - GRAY = iBeacon status not available
   - flashing = continously updating iBeacon distances (a.k.a. ranging)
5. Status
  - BLUE=IDLE, no connection established
  - GREEN=CONNECTED, server connection established
  - AMBER=ERROR OCCURED, WAITING FOR RECONNECT, app will automatically try to reconnect to the server
  - RED=ERROR, no connection to the server possible or transient errror condition

Tap on _Friends_ to see your position.

![](https://raw.github.com/wiki/owntracks/owntracks/assets/iphone/b-07.jpg)

### Expert stuff

The app's settings has a number of additional _Expert_ settings:

![](https://raw.github.com/wiki/owntracks/owntracks/assets/iphone/b-10.jpg)


![](https://raw.github.com/wiki/owntracks/owntracks/assets/iphone/b-11.jpg)

![](https://raw.github.com/wiki/owntracks/owntracks/assets/iphone/b-12.jpg)

### Waypoints

All manually published locations can be edited (by tapping on the `(I)` to add
a description. If the _Share_ flag is on, this waypoint is published to the
[[MQTT broker|MQTTbroker]] along with its location information. Setting a
description helps you remember particular points of interest.

If a description is entered and the share flag set, the location is published
to the MQTT broker as a waypoint once. Waypoints shared by other users are
displayed on the map and are visible in the _Friends/Locations_ table.

### Region monitoring (a.k.a. Geo Fences)

If the waypoint description is non-empty and a radius > 0 (meters) is set, the
app starts monitoring the circular region around the specified coordinates. 
Regions are shown on the map as blue-ish circles. If the
device is within a region, the corresponding circle turns red-ish. Every time
the devices enters or leaves a monitored region, an additional location message
is published to the MQTT broker, specifying whether the device is entering or leaving
said region.

![](https://raw.github.com/wiki/owntracks/owntracks/assets/iphone/b-ZZ1E3DDB8F.jpg)

For example, you can define a home region to ensure that the device publishes a
new location when coming home or leaving home even if you do not move more than
500m. Share your favorite places with your friends ("Best Sushi in Town"). Keep
a private note ("Parked Car here").

### Region Monitoring with iBeacons

Rather than setting the radius, you may add your iBeacon's UUID and optionally major and minor numbers
to the description to start region monitoring using iBeacons.

e.g.
* 'myBeacon:CA271EAE-5FA8-4E80-8F08-2A302A95A959:0001:CAFE'
reports region with description 'myBeacon' when the iBeacon identified with UUID = CA..., major = 0001 and minor = CAFE is in proximity

* 'myBeacons:CA271EAE-5FA8-4E80-8F08-2A302A95A959'
reports region with description 'myBeacons' when any iBeacon identified with UUID = CA..., with major and minor numbers irrelevant is in proximity

### Remote configuration

You can help your friends customize their copy of OwnTracks with [[remote configuration|RemoteConfig]].

### Map Display

* Displays a map with the current location and marks the last ~50 locations with timestamp and topic

* Shows a button to center the map on the current location and follow the current user location

* Shows a button to zoom out until all marked locations of user and friends are displayed.

* Connection indicator light shows current status of the MQTT server connection
  The server connection is established automatically when a new location shall be published.
  When the applicationo is moved to background, the connection is disconnected.
	* BLUE=IDLE, no connection established
	* GREEN=CONNECTED, server connection established
	* AMBER=ERROR OCCURED, WAITING FOR RECONNECT, app will automatically try to reconnect to the server
	* RED=ERROR, no connection to the server possible or transient errror condition

### Move mode

* See [[Location]].

### Background Mode

The Application supports background-mode
* "significant location changes" are automatically published to the [[MQTT broker|MQTTbroker]]
* app shows an application badge indicating the number of sent location updates since the app went into background mode
* app shows notifications (in notification center) when publishing the user's location

### UI buttons

1. First Button is User Tracking Mode: Follow with Heading, follow view north, show all friends, don't follow
2. Second Button is Map Mode: Map, Satellite, Hybrid
3. Third Button: Pin to publish manually (purple color), automatic publishes are red pins
4. Forth Button: Publish mode: manually (empty circle), normal (filled circle), move mode (car)
5. Fifth Button: iBeacon Ranging on/off (Full size: ranging off, small size/blinking, ranging on)
6. Sixth Button: Connection on/off (reconnect) and colored indicator for connection status

Status: shows URL and last error (invalid user or password, etc) as well as
effective settings, links to the documentation and the settings screens.

As from 5.4, taps on buttons are acknowledged by a short action sheet which pops up from the bottom of the screen.

As from version 5.4, the progress/backlog of messages either queued or waiting for acknowledgement is now shown at the bottom of the map.

![](https://raw.github.com/wiki/owntracks/owntracks/assets/iphone/b-stretchbar.png)

The progress bar is hidden if no messages are to be sent and appeares only if
messages are queued / unacknowledged.

The system network activity indicator (in top status bar) is now used to indicate actual
transmission of messages.


### Friends

The [[Friends]] feature shows self and all Friends published by the server,
their picture or OwnTracks default icon, and their last location.  Tapping on
the entry switches back to map centered on friend's last location.

Tapping on the disclosure indicator (little right-arrow) lists all received locations of the friend.
App keeps track of last 100 automatic own locations and 3 locations of others. Tapping on location entry centers the map on the selected location.

If the location was set manually, a disclosure indicator allows changing the remark of the location (e.g. parked my car here!, started my run here!). Manual locations can only be deleted manually.

Deleting locations or all locations of a friend is done by left-swipe on the entry.

Q. As regards the friends list: when is reverse geo-coding done?

Reverse geo-coding is done when displaying/editing location details by either
* tapping the info button of a location callout on the map or
* navigating via friends/locations/...

No geo-coding is done automatically in the background to limit mobile data usage.

### Friendly faces

If your iOS addressbook has an entry for, say, Jane Jolie, and Jane has an image associated with her addressbook entry, OwnTracks will show Jane's image on the map and on the [[Friends]] list, as soon as a location update for Jane is seen by the app.

In order to associate an MQTT topic with our friend (Jane, in this case), edit your addressbook entry on iOS for Jane and do either of the following:

* Create a new relashionship (like 'Spouse') called `OwnTracks` (case insensitive), and add your friend's topic name to that (e.g. `owntracks/jane/loc`)

The addressbook API might need a while to be refreshed, but you may be able to speed that up by swiping the Friends list downward until the activity indicator appears, then let go).

or...

Tap the Bookmark Button in the Navigation Bar on the Location screen. Select an entry from your Address Book.
The entry will be marked with a relationship to the current friend's topic name.

Beginning with iPhone app version 5.1, there's now a switch in Expert Mode settings titled _Update Address Book". If this is _on_, the app uses related names from the address book to identify topics and updates address book as described above. If the switch is _off_, the app maintains an internal reference to the address book record and doesn't modify the address book.


### Region Monitoring and Waypoints

For all manually published locations, a description, a region radius and a share flag can be edited.

Setting the description of a location helps you to remember places.

If a description is entered and the share flag set, the location is published to the MQTT broker as a `waypoint` once.
Waypoints shared by other users are displayed on the map and are visible in the Friends/Locations... table.

If the description is non-empty and a radius > 0 (meters) is set, the app starts monitoring the circular region around the coordinate. A region may be 'waypoint'.
The regions are shown on the map as blue-ish circles. If the device is within a region, the corresponding circle turns red-ish.

If the description is non-empty and includes a value UUID for an iBeacon, the app starts monitoring the iBeacon region. e.g. 'myBeacons:CA271EAE-5FA8-4E80-8F08-2A302A95A959'
monitors any iBeacon identified with UUID = CA..., with major and minor numbers irrelevant.

Everytime the devices enters or leaves a monitored region, an additional location message is published to the MQTT broker.

Use cases:
* Define a `home` region to insure that the device publishes a new location when coming home or leaving home even if you do not move more than 500m.
* Share your favorite places with your friends ("Best Sushi in Town").
* Keep a private note ("Parked Car here").
* Use iBeacons to accurately report enter/leave events for your home
* Use iBeacons to publish enter/leave events for individual rooms/floors in your home


### Why do location publishes sometimes seem to cease to work?

Here's what happens:

If the app goes into Background, the connection is disconnected because the app
cannot maintain the TCP connection in background.

If you bring the app back into foreground, you'll notice the BLUE connection
indicator, meaning disconnected, nothing to do.

When a location change is recorded (no matter if manual, significant, move or
region mode), a message is prepared and an attempt to connect to the broker is
started. If there is an error, connect will be retried after 2, 4, 8, ..., 64,
64, .... seconds until it succeeds.

BUT...

If the application is in background or is sent to the background, retries are
stopped until the next message is generated.

When you are stationary (e.g. at home), nothing will happen. The queued
messages will sit and wait until the app receives the next location event.

With automatic modes switched off, even when bringing the app to foreground, no
new location updates are generated.

Pressing the BLUE location indicator initiates a reconnect...the queue is
emptied and published to the server.

To avoid the situation, don't switch to manual mode.

This is mainly due to apps not being active whilst in background on iOS. The
operating system wakes up the app upon detection of a location change, which
doesn't happen when you're stationary.
