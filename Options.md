The PVR Client options listed below are accessible via the Kodi add-on management interface:    
   
* Kodi 16 "Jarvis":   
SYSTEM/Settings/Add-ons/My add-ons/PVR clients/HDHomeRun DVR PVR Client/Configure   

* Kodi 17 "Krypton" / Kodi 18 "Leia":   
Add-ons/Enter add-on browser/My add-ons/PVR clients/HDHomeRun DVR PVR Client/Configure   

## General

### Use network broadcast for device discovery (Version 1.0.4+)
This option provides a toggle that controls how the local network HDHomeRun devices are discovered.  When enabled, the PVR Client will use a UDP broadcast mechanism rather than requesting this information from the my.hdhomerun.com HTTP API.  If the information on the local devices seen at [my.hdhomerun.com](http://my.hdhomerun.com) is incorrect or incomplete, enable this option.

### Pause discovery tasks while streaming (Version 1.2.10+)
Enabling this option prevents all discovery tasks from executing while the PVR Client is streaming a Live TV channel or a Recorded TV program.  Systems with limited local network bandwidth or processing power constraints may benefit from enabling this option.   
   
### Prepend channel numbers to channel names
Enabling this option will prepend the channel number to the channel name reported in the Kodi Channels list as well as the Electronic Program Guide (EPG). When multiple PVR clients are installed, the Kodi option "Use channel numbers from backend" is disabled and the internal Kodi channel numbers will always be displayed.  This option can be used to enable an easier visual mapping between the internal Kodi channel numbers and the actual channel numbers. 
   
### Use season/episode number as title for recordings (Version 1.0.6+)
Enabling this option will replace the series title with the season/episode number for all recordings when this information is available from the backend DVR service.  This may provide a more usable experience as the series title is redundant when recordings are organized into directories based on the series title.  For example, the default (off) setting would indicate a recording such as "My Program / My Program (Best Episode Ever)" whereas enabling this option on would indicate the same recording as "My Program / S04E12 (Best Episode Ever)".  The actual season/episode designation displayed is provided as-is from the backend DVR service, it is not reformatted.
   
### Trigger recording discovery immediately after playback (Version 1.2.7+)
Enabling this option will trigger a refresh of the Recorded TV information as soon as playback of a Live TV channel or recording has ended rather than waiting for the next periodic refresh cycle to occur.

### Use backend genre string(s) in Electronic Program Guide (EPG) (Version 1.2.5+)
Enabling this option will disable the built-in EPG genre mapping functionality of the PVR client and instead provide the program genre string(s) directly to Kodi from the HDHomeRun DVR back-end.  Enabling this option will also eliminate the ability for Kodi to color-code the EPG -- all programs will appear in the default generic color.
   
### Show DRM protected channels in channel lineups (Version 1.2.5+)
Enabling this option will allow enabled DRM protected channels to appear in the Kodi channel lineup as well as the Electronic Program Guide (EPG).  DRM channels cannot currently be played through Kodi, an attempt to select one of these channels will result in a pop-up message stating "Channel {NAME} is marked as encrypted and cannot be played"
   
### Delete expired date/time recording rules after
This PVR Client automatically deletes expired date/time only recording rules after the specified interval. If you would prefer to not have this action occur set this option to "Never".
   
## Discovery Intervals
### Devices
Sets the interval at which the HDHomeRun devices on the local network are detected. It is recommended to leave this interval at the lowest acceptable value; accurate information about the available devices is critical for retrieval of data only accessible via the HDHomeRun DVR Service (Electronic Program Guide, Recording Rules, etc).
   
### Channel Lineups
Sets the interval at which the discovered tuner devices are polled to retrieve an updated channel lineup.  If a change is made to the HDHomeRun tuner's lineup it may take up to this long for the PVR Client to reflect that change.

### Electronic Program Guide (EPG) Metadata
Sets the interval at which the Electronic Program Guide metadata (channel names, channel logos, etc.) is retrieved from the HDHomeRun DVR backend services.

### Recordings
Sets the interval at which the HDHomeRun RECORD engine is polled to retrieve the list of available recordings.

### Recording Rules
Sets the interval at which the Recording Rule (Kodi: Timer Rule) information is retrieved from the HDHomeRun DVR backend services.  If multiple devices or software will be manipulating the Recording Rules, for example another Kodi instance or the HDHomeRun VIEW application, it is recommended to lower this value to allow the PVR Client to report accurate information.

### Recording Rule Episodes
Sets the interval at which the Recording Rule Episode (Kodi: Timer) information is retrieved from the HDHomeRun DVR backend services.  This information is used to create the individual Kodi Timers that reflect what episode(s) of a series may be recorded by the HDHomeRun RECORD engine.  Please see [Timers and Timer Rules](https://github.com/djp952/pvr.hdhomerundvr/wiki/Timers-and-Timer-Rules) for more information.  It is recommended to set this to the same interval as the Recording Rule discovery.

## Advanced
### Stream Live TV channels directly from tuner device(s) (Version 1.0.5+) 
   
When this option is disabled (default), the PVR Client uses the HDHomeRun RECORD engine for Live TV.  The HDHomeRun RECORD engine performs all tuner selection and pooling operations, and buffers the live stream so that it can be timeshifted. When this option is enabled, the PVR Client will select an available HDHomeRun device/tuner on its own, bypassing the HDHomeRun RECORD engine.  The main disadvantage to enabling this option is the loss of timeshifting (seek) capabilities for Live TV.
> NOTE: There is a bug in Kodi 17 "Krypton" that prevents the client from disabling the seek buttons when this option is enabled, however attempts to seek will fail leaving the stream at the current position.  This bug was resolved in Kodi 18 "Leia"

### Startup discovery task delay (seconds) (Version 1.0.10+)
Sets the amount of delay between PVR Client startup and execution of the initial HDHomeRun discovery tasks.  This option was added as a workaround for a deadlock condition in Kodi that can occur if PVR channel information is updated while the Electronic Program Guide is being created.  Slower systems may need to increase this delay if the Kodi User Interface is locking up during startup. As of version 1.1.0, this value is also used to delay discovery when Kodi has been waked from a sleep state.

### DVR stream read operation timeout (milliseconds) (Version 1.2.0+)
Sets the amount of time the client will wait for stream data to be available before reporting to Kodi that there is no data.  Systems on slow or unreliable network connections may benefit from increasing this setting to prevent Kodi from stopping the stream as "stalled", but any failure to read data from the stream will be problematic and at minimum cause buffering in Kodi.  It is recommended to leave this setting at the default 2500ms (2.5 seconds).

### DVR stream read operation minimum size (Version 1.2.0+)
Sets the minimum amount of data to return from the DVR stream to Kodi. Systems encountering a condition where a Live channel starts up normally but then almost immediately buffers may benefit from increasing this setting.  Increasing this value too high will cause the start of new Live channel streams to be delayed.

### DVR stream ring buffer size (Version 1.2.0+)
Sets the size of the internal ring buffer used to cache DVR stream data.  The contents of the ring buffer can also be used to execute small seek operations without having to stop and restart the stream if the data has not yet been overwritten.  While it may be tempting to increase this value there is little to no benefit -- the default value of 4 Megabytes should be sufficient for proper operation of the client.
