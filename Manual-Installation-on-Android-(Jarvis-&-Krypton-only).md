   
> :warning: These instructions do not apply to Kodi 18 "Leia" or newer Android installations.  As of Kodi 18 "Leia", Kodi now natively allows for installation of .zip file-based binary add-on packages. Please use the official Kodi APK(s) available from [kodi.tv](http://kodi.tv) or the [Google Play Store](https://play.google.com), and refer to [Installation on Kodi Leia (18.x)](https://github.com/djp952/pvr.hdhomerundvr/wiki/Installation-on-Kodi-Leia-(18.x)) or [Installation on Kodi Matrix (19.x)](https://github.com/djp952/pvr.hdhomerundvr/wiki/Installation-on-Kodi-Matrix-(19.x)) for instructions on how to install the .zip-based addon distribution.

Manual installation of the PVR Client on Android requires root access to the device and is not recommended. If possible, please use the repackaged Kodi .APK files for Android instead.  These .APK files are identical to the official Kodi .APK files, with the PVR client addon already injected. You can acquire the repackaged .APK files from either [Downloads for Kodi Jarvis (16.x)](https://github.com/djp952/pvr.hdhomerundvr/wiki/Downloads-for-Kodi-Jarvis-(16.x)) or [Downloads for Kodi Krypton (17.x)](https://github.com/djp952/pvr.hdhomerundvr/wiki/Downloads-for-Kodi-Krypton-(17.x)), as applicable.

## Requirements

* Rooted Android device running Kodi 16 "Jarvis" or Kodi 17 "Krypton"
* Access to the device through the Android Debug Bridge (ADB)

## Installation
### Push zip file to the device for installation via Kodi
You can do this any number of ways, for example via direct download, copying via USB, or with ADB.  Place the proper .zip file for your Android/Kodi system into a user storage location:
```
adb push {zipfile} /sdcard/
```

### Install the Add-on through Kodi
Use the normal steps to install a side-loaded add-on through Kodi, including allowing "Unknown Sources" if using Kodi 17.x "Krypton".  The installation itself should succeed, but on Kodi "Krypton" or Kodi "Jarvis" with the TV option already enabled the addon **will not be loaded correctly** and you will receive an error pop-up from Kodi to that effect.  This is the expected behavior.  Close Kodi after installation.

### Manually copy the libhdhomerundvr.so file into Kodi's data directory
The libhdhomerundvr.so file must be manually copied into Kodi's data directory in order for Android to allow it to be executed.  These steps require root access to the device/system.  Paths are "typical" and may vary per device/system.

You can acquire the libhdhomerundvr.so file by copying it from the location that Kodi installed it, or you can extract it from the installation .zip file and push it to the device.  Either method should be fine, the steps below will copy it from the location that Kodi installed it.

"{arch}" below indicates a directory name that varies based on the Android platform. "x86", "arm", etc. Use TAB auto-completion when typing the commands; there should only be one {arch} directory in the Kodi data area:
```
adb shell
cd /sdcard/Android/data/org.xbmc.kodi/files/.kodi/addons/pvr.hdhomerundvr
cp libhdhomerundvr.so /data/app/org.xbmc.kodi-1/lib/{arch}/
cd /data/app.org.xbmc.kodi-1/lib/{arch}/
chown libhdhomerundvr.so system:system
chmod 0755 libhdhomerundvr.so
```

### Enable the PVR Client in Kodi
Restart Kodi and make your way into the addon settings.  The "HDHomeRun DVR PVR Client" should be disabled.  Enable it.  On "Jarvis" you may also have to go into the TV settings and re-check the "Enabled" box.

### Updating
To update the version of this PVR Client on Android, you follow the same basic steps.  Install the updated addon through Kodi first, then close Kodi.  Manually replace the libhdhomerundvr.so file in the Kodi data directory with the updated version.  Unlike a new installation, Kodi will not error out if the library is not copied; it will continue to load and run the old version.

### Removal
If you managed to get it all working and want to uninstall the PVR Client, you should remove it through Kodi normally and then go into the Kodi data directory and manually delete the libhdhomerundvr.so file that was copied in. Uninstalling/reinstalling Kodi should also take of that step without necessarily clearing any of your user-specific data.
