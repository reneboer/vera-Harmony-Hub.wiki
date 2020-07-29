To simplify integration with other devices you can issue HTTP commands to your Vera as a proxy to control your Hub.
Use the http commands `get_config`, `get_automation_config`, `list_activities`, `list_devices`, `list_lamps`, `list_device_commands`, `update_config`, `get_current_activity_id`, `power_off`, `start_activity`, `issue_device_command`, `issue_sequence_command`, `change_channel`, `set_sleep_timer`, `cancel_sleep_timer`, `find_activity_by_name`, `find_activity_by_id`, `find_device_by_name`, `find_device_by_id`, `find_sequence_by_name`, `find_sequence_by_id`, as described next to find out all arguments you can use with these functions.

When starting an activity or sending a command any set notifications or Scene trigger will fire.

Replace 192.168.1.1 with your Vera IP address and 66 your main plug-in ID:

Get full configuration for Activities and Devices;
````
http://192.168.1.1/port_3480/data_request?id=lr_Harmony66&cmd=get_config
````

Get automation configuration. This includes for example Hue Lights (fully supported);
````
http://192.168.1.1/port_3480/data_request?id=lr_Harmony66&cmd=get_config
````

List all activities;
````
http://192.168.1.1/port_3480/data_request?id=lr_Harmony66&cmd=list_activities
````

List all devices;
````
http://192.168.1.1/port_3480/data_request?id=lr_Harmony66&cmd=list_devices
````

List all device commands for device 21133494;
````
http://192.168.1.1/port_3480/data_request?id=lr_Harmony66&cmd=list_device_commands&cmdp1=21133494
````

Start the activity 10439329;
````
http://192.168.1.1/port_3480/data_request?id=lr_Harmony66&cmd=start_activity&cmdp1=10439329
````

Start the activity Watch TV;
````
http://192.168.1.1/port_3480/data_request?id=lr_Harmony66&cmd=start_activity&cmdp1="Watch TV"
````

Turn the Hub off;
````
http://192.168.1.1/port_3480/data_request?id=lr_Harmony66&cmd=power_off
````

Start the Button sequence Show Recordings;
````
http://192.168.1.1/port_3480/data_request?id=lr_Harmony66&cmd=issue_sequence_command&cmdp1="Show Recordings"
````

Get the current Activity ID;
````
http://192.168.1.1/port_3480/data_request?id=lr_Harmony66&cmd=get_current_activity_id
````

Issue a device command for device holding button for five seconds;
````
http://192.168.1.1/port_3480/data_request?id=lr_Harmony66&cmd=issue_device_command&cmdP1=21447853&cmdP2=VolumeUp&cmdP3=5
````

Set the Sleep Timer to fire in 900 seconds (15 minutes);
````
http://192.168.1.1/port_3480/data_request?id=lr_Harmony66&cmd=set_sleep_timer&cmdP1=900
````

[Back to User Guide index](https://github.com/reneboer/vera-Harmony-Hub/wiki/User-Guide)