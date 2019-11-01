## General
> Configures general PVR behavior settings   
   
| Setting | Description | Default |
| :-- | :-- | :--: |
| Pause discovery tasks while streaming | When set to __`ON`__ the PVR will disable all discovery tasks while a Live TV or Recorded TV stream is in progress. | __`OFF`__ |
| Prepend channel numbers to channel names | When set to __`ON`__ the channel number will be prepended to the channel name when reported to Kodi. For example channel 511 `WBALDT` would become `511 WBALDT`. | __`OFF`__ |
| Use season/episode number as title for recordings | When set to __`ON`__ the title for recordings will be replaced with the season and episode number when available. For example `The Blacklist (Zarak Mosadek)` would become `S05E18 (Zarak Mosadek)`. | __`OFF`__ |
| Trigger recording discovery immediately after playback | When set to __`ON`__ a Recording discovery will be initiated immediately after any Live TV or Recorded TV stream has ended. | __`OFF`__ |
| Use backend genre string(s) in Electronic Program Guide (EPG) | When set to __`ON`__ the EPG genre string(s) will be set to the string(s) provided by the backend instead of attempting to map them into Kodi-specific genres. Enabling this option will also disable Kodi's ability to color-code the EPG listings. | __`OFF`__ |
| Prepend season/episode number to episode name in EPG <sup>1</sup> | When set to __`ON`__ the season and episode number of the program will be prepended to the episode name in the EPG. For example `Vampirina - The Plant Predicament; Mummy Mayhem` would become `Vampirina - S01E04 The Plant Predicament; Mummy Mayhem`. | __`OFF`__ |
| Show DRM protected channels in channel lineups | When set to __`ON`__ channels marked as DRM-protected by the HDHomeRun tuner device(s) will still be listed in the Kodi channel lineups. | __`OFF`__ |
| Use channel names from tuner device(s) in channel lineups | When set to __`ON`__ the channel names reported to Kodi will be the names provided by the HDHomeRun tuner device(s) instead of the backend EPG data. | __`OFF`__ |
| Disable specialized Recorded TV category folders | When set to ON Recorded TV episodes with specialized category names (Movies, News, Specials, Sporting Events, etc.) will not be grouped into folders corresponding to those specialized category names. | __`OFF`__ |
| Append repeat indicators to applicable episode names | When set to ON repeat indicators will be appended to episode names for recordings and EPG listings if the episode aired more than 24 hours after its original air date. | __`OFF`__ |
| Delete expired date/time recording rules after | Specifies the age at which an expired date/time recording rule (timer rule) will be automatically deleted. Set to __`Never`__ to disable this functionality. | __`1 Day`__ |
   
> <sup>1</sup> Applicable to Kodi 16 "Jarvis" and Kodi 17 "Krypton" only   
   
## Discovery Intervals
> Specifies the amount of time between refreshes of the PVR data   
   
| Setting | Description | Default |
| :-- | :-- | :--: |
| Devices | Specifies the interval between re-discovery of the HDHomeRun tuner and HDHomeRun RECORD device(s) on the local network. | __`10 Minutes`__ |
| Channel Lineups | Specifies the interval between re-discovery of available channel lineups from previously discovered HDHomeRun tuner device(s). | __`45 Minutes`__ |
| Electronic Program Guide (EPG) Metadata | Specifies the interval between re-discovery of the EPG metadata (channel identifiers, names, logo images) from the HDHomeRun backend services. | __`1 Hour`__ |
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
   
## Advanced
> Configures advanced PVR settings   
   
| Setting | Description | Default |
| :-- | :-- | :--: |
| Use HTTP cloud-based device discovery | When set to __`ON`__ the PVR will use the cloud-based backend to discover available HDHomeRun devices instead of a UDP broadcast on the local network. | __`OFF`__ |
| Stream Live TV channels directly from tuner device(s) <sup>1</sup> <sup>2</sup> | When set to __`ON`__ Live TV channels will be streamed directly from an available HDHomeRun tuner device instead of the HDHomeRun RECORD device. Enabling this option will also disable Kodi's ability to perform seek operations. | __`OFF`__ |
| Startup discovery task delay (seconds) | Specifies the amount of delay inserted between PVR startup and execution of the initial discovery tasks. | __`3`__ |
| DVR stream read operation minimum size <sup>3</sup> | Specifies the minimum amount of data to return to Kodi as a single chunk of Live TV or Recorded TV stream data. | __`4 KiB`__ |
| DVR stream read chunk size <sup>4</sup> | Specifies the amount of data Kodi will request as a single chunk of Live TV or Recorded TV streams. | __`4 KiB`__ |
| DVR stream ring buffer size | Specifies the size of the internal ring buffer used to cache Live TV and Recorded TV stream data. | __`1 MiB`__ |
| Invalidate tuner device authorization codes after | Specifies the amount of time after which cached HDHomeRun tuner device authorization strings will be considered invalid. | __`20 Hours`__ |
   
> <sup>1</sup> HDHomeRun "Demo" channels, when available, are always streamed directly from the HDHomeRun tuner device(s), this option has no effect for those channels   
   
> <sup>2</sup> There is a limitation in Kodi 17 "Krypton" that prevents disabling the seek buttons when this option is enabled, however attempts to seek on a tuner-direct Live TV stream will fail leaving the stream at the current position   
   
> <sup>3</sup> Applicable to Kodi 16 "Jarvis" and Kodi 17 "Krypton" only   
   
> <sup>4</sup> Applicable to Kodi 18 "Leia" only   