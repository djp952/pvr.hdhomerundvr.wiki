**MB - THIS PAGE IS OUTDATED AND NEEDS TO BE REFRESHED**

### Live TV
Live TV streaming and timeshifting services are provided via the local HDHomeRun RECORD storage engine.  The storage engine manages tuner pooling and selection automatically.  The PVR Client implements a custom live stream implementation that adheres to the HDHomeRun RECORD requirements, enabling support for bi-directional seek timeshifting operations via the standard Kodi FF/RW/Skip controls.  Transcoding of the Live TV stream is not currently supported.

### Channels and Channel Groups
The Kodi Channel Lineup is driven by the HDHomeRun tuner device configuration, which can be set by navigating to [my.hdhomerun.com](https://my.hdhomerun.com) and selecting the tuner device(s) listed under "HDHomeRun Hardware". (NOTE: Windows 10 users may have to use Internet Explorer rather than Edge to perform this operation).  Channels disabled (red X) through this interface will not appear in Kodi.

Three custom Kodi Channel Groups are provided by the PVR Client
* Favorite Channels - Channels marked as favorite (starred) in the HDHomeRun tuner device configuration
* HD Channels - Channels reported as HD by the HDHomeRun tuner devices
* SD Channels - Channels reported as non-HD by the HDHomeRun tuner devices

### Electronic Program Guide (EPG)
The Electronic Program Guide data is retrieved from the HDHomeRun DVR backend service.  While it is advertised that the HDHomeRun DVR service provides subscribers up to 2 weeks of EPG data this PVR Client currently only accesses the bulk channel lineup Guide data (approx. 4 hours of information) or, as of version 1.0.2, optionally accesses the data on a per-channel basis providing slightly more data.  Please see the [Electronic Program Guide Data](https://github.com/djp952/pvr.hdhomerundvr/wiki/Options/#electronic-program-guide-data-version-102) option description.

### Recordings
Recordings on the local network HDHomeRun RECORD storage device are listed in folders by series (similar to how Windows Media Center displays recordings) and include the date/time, synopsis and series thumbnail images.  "Delete and re-record" support is provided via the right-click "Client Actions" menu option in Kodi.

### Timers and Timer Rules
Big topic. Please see the [Timers and Timer Rules](https://github.com/djp952/pvr.hdhomerundvr/wiki/Timers-and-Timer-Rules) page