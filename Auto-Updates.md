Function added with version: 0.2.04n


Update notifications can be disabled by setting "$automatically_check_for_updates=false" in the "config.php" file.

As default ECAD PHP FIlE HUB hub checks every 24 hours if there is a new version available and will give the user admin a notification and the option to automatically download the update.

You can set the update check intercal by setting "$UpdateRecheckTimer" to your desired frequenzy (in seconds). Default: 86400 (24 Hours)


----------------------------------
### How it works
when recheck timer has been exceeded: get newest release --> when tag is different set update available
when update available show update available
when update has been confirmed from admin: check if update is available, download update.php from the newest release, refresh web page