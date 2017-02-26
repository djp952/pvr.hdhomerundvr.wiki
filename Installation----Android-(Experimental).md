CAUTION: Android support is considered experimental and requires a rooted device/system to apply a workaround.  If you are not comfortable rooting your device/system please do not continue.  I will not be providing instructions on how to root any Android devices, you are on your own there.

# Requirements

* Rooted Android device/system running Kodi 16.1 "Jarvis" or Kodi 17.x "Krypton"
* Access to the device through the Android Debug Bridge (ADB)

## Push zip file to the device for installation via Kodi
You can do this any number of ways, for example via direct download, copying via USB, or with ADB.  Place the proper .zip file for your Android/Kodi system into a user storage location:
```
adb push {zipfile} /sdcard/
```

## Install the Add-on through Kodi
Use the normal steps to install a side-loaded add-on through Kodi, including allowing "Unknown Sources" if using Kodi 17.x "Krypton".  The installation itself should succeed, but the addon will not be loaded correctly.  Close Kodi after installation.

## Manually copy the libhdhomerundvr.so file into Kodi's data directory
The libhdhomerundvr.so file must be manually copied into Kodi's data directory in order for Android to allow it to be executed.  These steps require root access to the device/system.  Paths are "typical" and may vary per device/system.
