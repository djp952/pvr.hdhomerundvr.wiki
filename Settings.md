#### Accessing the PVR Settings
* From the Kodi Add-ons browser, select __`My add-ons`__
* Select __`PVR clients`__
* Select __`HDHomeRun DVR PVR Client`__
* Select __`Configure`__

***
## General
> Configures general PVR behavior settings   
   
| Setting | Description | Default |
| :-- | :-- | :--: |
| Pause discovery tasks while streaming | When set to __`ON`__ the PVR will disable all discovery tasks while a Live TV or Recorded TV stream is in progress. | __`OFF`__ |
| Trigger recording discovery immediately after playback | When set to __`ON`__ a Recording discovery will be initiated immediately after any Live TV or Recorded TV stream has ended. | __`OFF`__ |
| Show DRM protected channels in channel lineups | When set to __`ON`__ channels marked as DRM-protected by the HDHomeRun tuner device(s) will still be listed in the Kodi channel lineups. | __`OFF`__ |
| Disable backend channel logo images | When set to __`ON`__ the channel logo images provided by the backend will not be made available to Kodi. | __`OFF`__ |
| Delete expired date/time recording rules after | Specifies the age at which an expired date/time recording rule (timer rule) will be automatically deleted. Set to __`Never`__ to disable this functionality. | __`1 Day`__ |
   
## Interface
> Configures PVR interface settings   
   
| Setting | Description | Default |
| :-- | :-- | :--: |
| Prepend channel numbers to channel names | When set to __`ON`__ the channel number will be prepended to the channel name when reported to Kodi. For example channel 511 `WBALDT` would become `511 WBALDT`. | __`OFF`__ |
| Use season/episode number as title for recordings | When set to __`ON`__ the title for recordings will be replaced with the season and episode number when available. For example `The Blacklist (Zarak Mosadek)` would become `S05E18 (Zarak Mosadek)`. | __`OFF`__ |
| Use backend genre string(s) in Electronic Program Guide (EPG) | When set to __`ON`__ the EPG genre string(s) will be set to the string(s) provided by the backend instead of attempting to map them into Kodi-specific genres. Enabling this option will also disable Kodi's ability to color-code the EPG listings. | __`OFF`__ |
| Preferred channel name format | Specifies the preferred format of the channel names reported to Kodi. When the selected format is not available a fallback format will be selected automatically. | __`XMLTV station`__ |
| Disable specialized Recorded TV category folders | When set to __`ON`__ Recorded TV episodes with specialized category names (Movies, News, Specials, Sporting Events, etc.) will not be grouped into folders corresponding to those specialized category names. | __`OFF`__ |
| Append repeat indicators to applicable episode names <sup>1</sup> | When set to __`ON`__ repeat indicators will be appended to episode names for recordings and EPG listings if the episode aired more than 24 hours after its original air date. | __`OFF`__ |
| Append repeat indicators to applicable recording names <sup>2</sup> | When set to __`ON`__ repeat indicators will be appended to recording episode names if the recording is not flagged as the first airing. | __`OFF`__ |
| Use Original Air Date timestamp for Recorded TV programs | When set to __`ON`__ the timestamp reported for Recorded TV programs will be set to the Original Air Date timestamp instead of the recording timestamp.  | __`OFF`__ |
| Report actual start and end times for upcoming timers | When set to __`ON`__ any specified reording rule (Kodi Timer Rule) start and end time padding will be applied to recording rule episodes (Kodi Timers). | __`OFF`__ |
   
> <sup>1</sup> Kodi 18 "Leia" only   
> <sup>2</sup> Kodi 19 "Matrix" only   
   
## Discovery Intervals
> Specifies the amount of time between refreshes of the PVR data   
   
| Setting | Description | Default |
| :-- | :-- | :--: |
| Devices | Specifies the interval between re-discovery of the HDHomeRun tuner and HDHomeRun RECORD device(s) on the local network. | __`10 Minutes`__ |
| Channel Lineups | Specifies the interval between re-discovery of available channel lineups from previously discovered HDHomeRun tuner device(s). | __`45 Minutes`__ |
| Recordings | Specifies the interval between re-discovery of available recordings from previously discovered HDHomeRun RECORD device(s).  | __`10 Minutes`__ |
| Recording Rules | Specifies the interval between re-discovery of available recording rules (Kodi Timer Rules) from the HDHomeRun backend services. | __`2 Hours`__ |
| Recording Rule Episodes | Specifies the interval between re-discovery of available recording rule episodes (Kodi Timers) from the HDHomeRun backend services. | __`2 Hours`__ |
   
## EDL
> Configures Edit Decision List support   
   
| Setting | Description | Default |
| :-- | :-- | :--: |
| Enable Edit Decision List (EDL) support for Recorded TV | Enables support for detection of Comskip Edit Decision List (EDL) files. | __`OFF`__ |
| EDL file path | Specifies the base path to search for Recorded TV Edit Decision List (EDL) files. | __`NOT SPECIFIED`__ |
| Use simplified (flattened) file hierarchy | When set to __`ON`__ only the base path will be searched for Edit Decision List (EDL) files.  When set to __`OFF`__ Edit Decision List (EDL) files must be located in a subdirectory that matches the series name as displayed in Kodi. | __`OFF`__ |
| Report CUT indicators as COMBREAK indicators | When set to __`ON`__ Edit Decision List (EDL) CUT indicators will be treated as COMSKIP indicators. | __`OFF`__ |
| CUT indicator start time padding | Specifies the amount of time to artificially add to each entry present in the Edit Decision List (EDL) file. | __`0`__ |
| CUT indicator end time padding | Specifies the amount of time to artificially subtract from each entry present in the Edit Decision List (EDL) file.  | __`0`__ |
   
## Radio Channels
> Configures Radio Channel mapping support   
   
| Setting | Description | Default |
| :-- | :-- | :--: |
| Enable Radio channel mappings | When set to __`ON`__ any channel numbers/ranges specified in the Radio channel mapping file will be moved from TV to Radio in Kodi. | __`OFF`__ |
| Radio channel mapping file | Specifies the path to the Radio channel mapping file. This is a text file that lists either individual channel numbers `("4.1", "1800")` or a range of channel numbers `("4.1-4.3", "1800-1899")` to be moved from TV to Radio in Kodi. List one channel number or one channel range in each line of the file. | __`NOT SPECIFIED`__ |
| Suppress video streams during playback | When set to __`ON`__ any video streams associated with a mapped Radio channel will be suppressed during playback.  | __`OFF`__ |
   
## Advanced
> Configures advanced PVR settings   
   
| Setting | Description | Default |
| :-- | :-- | :--: |
| Use HTTP cloud-based device discovery | When set to __`ON`__ the PVR will use the cloud-based backend to discover available HDHomeRun devices instead of a UDP broadcast on the local network. | __`OFF`__ |
| Stream Live TV channels directly from tuner device(s) <sup>1</sup> | When set to __`ON`__ Live TV channels will be streamed directly from an available HDHomeRun tuner device instead of the HDHomeRun RECORD device. Enabling this option will also disable Kodi's ability to perform seek operations. | __`OFF`__ |
| Preferred tuner streaming protocol | Specifies the preferred network protocol to use when streaming directly from HDHomeRun tuner device(s). When set to __`HTTP`__ the modern HDHomeRun streaming protocol will be used. When set to __`RTP/UDP`__ the legacy HDHomeRun streaming protocol will be used. | __`HTTP`__ |
| Disable blocking of DRM protected channel streams | When set to __`ON`__ channels marked as DRM protected by the HDHomeRun tuner device(s) will not be blocked from playback attempts. | __`OFF`__ |
| DVR stream read operation minimum size | Specifies the amount of data Kodi will request as a single chunk of Live TV or Recorded TV streams. | __`4 KiB`__ |
| Invalidate tuner device authorization codes after | Specifies the amount of time after which cached HDHomeRun tuner device authorization strings will be considered invalid. | __`20 Hours`__ |
   
> <sup>1</sup> HDHomeRun "Demo" channels, when available, are always streamed directly from the HDHomeRun tuner device(s), this option has no effect for those channels   
