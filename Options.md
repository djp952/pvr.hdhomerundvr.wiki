The PVR Client options listed below are accessible via the Kodi add-on management interface:    
   
* Kodi 16.1 "Jarvis": SYSTEM/Settings/Add-ons/My add-ons/PVR clients/HDHomeRun DVR PVR Client/Configure    
* Kodi 17.x "Krypton": Add-ons/Enter add-on browser/My add-ons/PVR clients/HDHomeRun DVR PVR Client/Configure   

## General
### Electronic Program Guide Data (Version 1.0.2+)
This option provides a toggle that controls the level of Electronic Program Guide (EPG) data the PVR Client will retrieve.  The default option "Basic (4 Hours)" accesses bulk guide data from the backend service, which provides approximately 4 hours of program information.  The option "Extended (8 Hours)" access the per-channel guide data from the backend service, which provides approximately 8 hours of program information.  Leaving this option at "Basic (4 Hours)" is recommended -- while more data is available with the "Extended (8 Hours)" option it needs to be retrieved with a backend request against every channel individually.  The time required to load the guide data increases exponentially while only acquiring twice as much usable information.

### Use network broadcast for device discovery (Version 1.0.4+)
This option provides a toggle that controls how the local network HDHomeRun devices are discovered.  When enabled, the PVR Client will use a UDP broadcast mechanism rather than requesting this information from the my.hdhomerun.com HTTP API.  If the information on the local devices seen at [my.hdhomerun.com](http://my.hdhomerun.com) is incorrect or incomplete, enable this option.

### Pause discovery while streaming Live TV channels
Enabling this option prevents all discovery tasks from executing while the PVR Client is streaming a Live TV channel.  Systems with limited local network bandwidth or processing power constraints may benefit from enabling this option.   
   
### Prepend channel numbers to channel names
Enabling this option will prepend the channel number to the channel name reported in the Kodi Channels list as well as the Electronic Program Guide (EPG). When multiple PVR clients are installed, the Kodi option "Use channel numbers from backend" is disabled and the internal Kodi channel numbers will always be displayed.  This option can be used to enable an easier visual mapping between the internal Kodi channel numbers and the actual channel numbers. 
   
### Use season/episode number as title for recordings (Version 1.0.6+)
Enabling this option will replace the series title with the season/episode number for all recordings when this information is available from the backend DVR service.  This may provide a more usable experience as the series title is redundant when recordings are organized into directories based on the series title.  For example, the default (off) setting would indicate a recording such as "My Program / My Program (Best Episode Ever)" whereas enabling this option on would indicate the same recording as "My Program / S04E12 (Best Episode Ever)".  The actual season/episode designation displayed is provided as-is from the backend DVR service, it is not reformatted.
   
### Delete expired date/time recording rules after
This PVR Client automatically deletes expired date/time only recording rules after the specified interval. If you would prefer to not have this action occur set this option to "Never".
   
## Discovery Intervals
### Devices
Sets the interval at which the HDHomeRun devices on the local network are detected. It is recommended to leave this interval at the lowest acceptable value; accurate information about the available devices is critical for retrieval of data only accessible via the HDHomeRun DVR Service (Electronic Program Guide, Recording Rules, etc).
   
### Channel Lineups
Sets the interval at which the discovered tuner devices are polled to retrieve an updated channel lineup.  If a change is made to the HDHomeRun tuner's lineup it may take up to this long for the PVR Client to reflect that change.

### Electronic Program Guide (EPG)
Sets the interval at which the Electronic Program Guide data is retrieved from the HDHomeRun DVR backend services.  The DVR service only provides a few hours worth of information for each channel, so it is recommended to leave this interval set relatively low to avoid gaps in the EPG data.

### Recordings
Sets the interval at which the HDHomeRun RECORD engine is polled to retrieve the list of available recordings.

### Recording Rules
Sets the interval at which the Recording Rule (Kodi: Timer Rule) information is retrieved from the HDHomeRun DVR backend services.  If multiple devices or software will be manipulating the Recording Rules, for example another Kodi instance or the HDHomeRun VIEW application, it is recommended to lower this value to allow the PVR Client to report accurate information.

### Recording Rule Episodes
Sets the interval at which the Recording Rule Episode (Kodi: Timer) information is retrieved from the HDHomeRun DVR backend services.  This information is used to create the individual Kodi Timers that reflect what episode(s) of a series may be recorded by the HDHomeRun RECORD engine.  Please see [Timers and Timer Rules](https://github.com/djp952/pvr.hdhomerundvr/wiki/Timers-and-Timer-Rules) for more information.  It is recommended to set this to the same interval as the Recording Rule discovery.

## Advanced
### Stream Live TV channels directly from tuner device(s) (Version 1.0.5+)
_Changing this option requires Kodi to be restarted to take effect_   
   
When this option is disabled (default), the PVR Client uses the HDHomeRun RECORD engine in conjunction with an internal stream buffer mechanism for Live TV.  The HDHomeRun RECORD engine performs all tuner selection and pooling operations, and buffers the live stream so that it can be timeshifted (allows for seek in Kodi to work).  When this option is enabled, the PVR Client will select an available HDHomeRun device/tuner on its own and provide a direct stream URL to Kodi, bypassing the HDHomeRun RECORD engine and the internal stream buffer mechanism.  The main disadvantage to enabling this option is the loss of timeshifting (seek) capabilities for Live TV.  This option was added specifically to support the "DSPlayer" Kodi fork on Windows; typically there will be no need to enable this option.

### Startup discovery task delay (seconds) (Version 1.0.10+)
Sets the amount of delay between PVR Client startup and execution of the initial HDHomeRun discovery tasks.  This option was added as a workaround for a deadlock condition in Kodi that can occur if PVR channel information is updated while the Electronic Program Guide is being created.  Slower systems may need to increase this delay if the Kodi User Interface is locking up during startup.  Adding this delay has had other positive effects, especially on slower Windows-based systems, it is recommended not to reduce it below the default value of 3 seconds.