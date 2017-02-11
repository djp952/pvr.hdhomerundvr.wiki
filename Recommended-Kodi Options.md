_The following represents Kodi options that I recommend setting to ensure the best experience with this PVR Client.  None of these settings are required for proper operation._

### Enable Use channel numbers from backend
_(Requires "Advanced" or "Expert" settings level in Kodi)_
* Kodi 16.1 "Jarvis": SYSTEM/Settings/TV/General/**Use channel numbers from backend**
* Kodi 17.0 "Krypton": Settings/PVR & Live TV/General/**Use channel numbers from backend**

Setting this option will replace the internal Kodi channel numbers displayed in the Channel list as well as the Electronic Program Guide (EPG) with the channel numbers reported by this PVR Client.  Note that if you have more than one PVR Client installed, this option has no effect and Kodi will continue to use it's internal channel numbers.  Also see the PVR Client option [Prepend channel numbers to channel names](https://github.com/djp952/pvr.hdhomerundvr/wiki/Options#prepend-channel-numbers-to-channel-names).

### Set Electronic Program Guide (EPG) update interval to 30 minutes
_(Requires "Advanced" or "Expert" settings level in Kodi)_
* Kodi 16.1 "Jarvis": SYSTEM/Settings/TV/Guide/**Update interval**
* Kodi 17.0 "Krypton": Settings/PVR & Live TV/Guide/**Update interval**

Lowering the EPG update interval in Kodi helps prevent holes from forming in the EPG data.  The HDHomeRun DVR service currently only provides EPG data for a few hours into the future, this option will increase the rate at which Kodi requests EPG data from the PVR Client and provide a more seamless experience.

### Disable Display a notification on timer updates
_(Requires "Advanced" or "Expert" settings level in Kodi)_
* Kodi 16.1 "Jarvis": SYSTEM/Settings/TV/Recording/**Display a notification on timer updates**
* Kodi 17.0 "Krypton": Settings/PVR & Live TV/Recording/**Display a notification on timer updates**

This PVR Client can cause a lot of pop-up messages related to timers.  Each time the Electronic Program Guide (EPG) or a Timer/Timer Rule is updated a check is made to determine what episode(s) of a series may be recorded by the HDHomeRun RECORD storage engine; there is currently no way to know whether or not it will actually be recorded so the PVR Client reports all potential recordings to Kodi.  If a timer-enabled show airs often you will get pop-ups from Kodi each time an episode of that show rolls into or out of the current EPG data window.


