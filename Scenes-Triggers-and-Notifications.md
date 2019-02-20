You can use the Harmony Hub plugin to send notifications or to trigger scenes.

![Notification](https://github.com/reneboer/wikiImages/blob/master/HH_WikiImageNotification.png)

![Scene Trigger](https://github.com/reneboer/wikiImages/blob/master/HH_WikiImageScene.png)

The triggers available are:

Harmony Activity is changed to: This will fire when the activity is completely started.

Harmony is starting activity: This will fire when an activity is starting, but not yet done.

The Hub status is changing: When the hub has been turned off, after the PowerOff command, or activity ID = -1. When an Activity is starting on device, an activity is being started. When an Activity is active on device, all steps to start an activity have completed. Whenever the device is turning off, the PowerOff command is turning off all devices.
For the main harmony Hub Control device, the trigger will occur when the selected activity is turned on. Either via clicking the Buttons, a Scene, a luup.call_action command or when you start the activity via your Harmony remote or mobile App.

A device is turned on or off: Whenever the Hub is turned on (activity is not PowerOff). Whenever the device is turned off (activity is PowerOff)

![Device Notification](https://github.com/reneboer/wikiImages/blob/master/HH_WikiImageDeviceNotification.png)

Notifications or triggers for the child devices will only happen via clicking the Buttons, a Scene, or a luup.call_action command on the Vera. They will not fire when the Harmony remote or mobile App is used.

Next: [Polling the Hub](https://github.com/reneboer/vera-Harmony-Hub/wiki/Polling-the-Hub)

[Back to User Guide index](https://github.com/reneboer/vera-Harmony-Hub/wiki/User-Guide)
