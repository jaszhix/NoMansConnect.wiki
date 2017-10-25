**I can't teleport and locations won't sync.**

This was fixed in v0.19.0. Please make sure you are using the latest version.

**My username reset to Explorer.**

This could be caused by editing ```settings.json``` in C:/Users/-you-/AppData/Roaming/NoMansConnect while the app is open. If this happens, close the app, and edit the ```username``` property in the settings JSON file. Make sure which ever editor you used to do this is closed before relaunching NMC.

**I upgraded to 0.3.1 and my locations are not uploading/updating.**

Try clearing the contents of C:/Users/-you-/AppData/Roaming/NoMansConnect, and restart the app. Your locations will be re-downloaded from the server as you scroll through shared locations.

**My explored locations don't have screenshots automatically.**

This is opt-in, go to the tool menu at the top and click "Screenshots: Manual" to toggle auto capturing.

**Images are broken.**

Make sure you are using version 0.6.0.

**My automatically captured screenshots are black.**

This feature only works when NMS is in borderless mode.

**I can't register locations, or modify my existing locations.**

Due to API changes, you must be on version 0.6.0+ to modify your locations.

**I can't teleport to stored locations.**

Make sure you are running the app in administrator mode. This is the only feature of the app requiring it until I replace nmssavetool and encrypt the saves natively.

**I can't download any new locations.**

After upgrading to 0.9.0 you may need to clear your remote cache. This option can be found in the tool menu in the top navigation.

**I teleported to a location and my game is crashing.**

Some locations are uploaded by users using certain mods that create non-standard location data, and other users using that location data without the mods can brick their game. Provided people specify their NMS install path, a list of mods will be attached to locations in order to prevent this. If this happens, teleporting to a known working location usually fixes it.

**Things that connect to remote servers are scary!**

Only data needed to fulfill the functionality of the app is sent to the NMS Connect API. It is contacting neuropuff.com. 