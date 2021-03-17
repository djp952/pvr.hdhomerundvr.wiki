## Radio Channel Mappings

As of Version 3.5.0 (Leia) / Version 4.5.0 (Matrix), the addon has the capability to map TV channels into the Radio section of Kodi. This may be useful for TV channels that are audio-only or for TV channels like [MusicChoice](https://musicchoice.com/) that are primarily audio streams with nothing more than still images as the video stream.

### Enabling Radio Channel Mappings
* From the Kodi Add-ons browser, select __`My add-ons`__
* Select __`PVR clients`__
* Select __`HDHomeRun DVR PVR Client`__
* Select __`Configure`__
* Select the __`Radio Channels`__ settings group
* Toggle the __`Enable radio channel mappings`__ setting to __`ON`__
* Configure the __`Radio channel mapping file`__ setting

### Creating the Radio Channel Mappings file
The addon has no means to automatically determine what channel(s) should be mapped to Radio, and therefore a user-defined configuration file must be created. This is a simple text file that lists either individual channel numbers or a range of channel numbers on each line. Over-the-air (OTA) channels in the format of CHANNEL.SUBCHANNEL (__`4.1`__, __`26.4`__) and Cable channels in the format of CHANNEL (__`511`__, __`1862`__) are processed separately to avoid any strange overlap problems when specifying a channel range.

The Radio Channel Mappings file must be saved in a location accessible to Kodi so that it can be browsed to via the addon settings. For multiple Kodi installations saving this file on a network share accessible to all Kodi instances allows the file to be shared.

#### Example Radio Channel Mappings file
In this example, the following channels will be mapped to Radio: 4.4 (OTA), 5.3 (OTA), 6.1-6.6 (OTA), 1800 (Cable), 1801 (Cable), and 1802-1899 (Cable). Note that each individual channel number or channel range must be specified on a single line of text:

```
4.4
5.3
6.1-6.6
1800
1801
1802-1899
```

### Suppressing the video stream for mapped channels
> ⚠️ This feature should be considered experimental in nature and may not yield the expected results   

The addon provides an option, __`Suppress video streams during playback`__ that will also suppress the video stream(s) for any channels mapped as Radio. Enabling this option turns on an MPEG-TS packet filter that will apply to both Live and Recorded content associated with the mapped channel. This packet filter **does not** modify any Recorded content, it is applied during playback only.

The packet filter monitors the incoming MPEG-TS transport stream and manipulates the Program Map Table (PMT) to invalidate the video Elementary Stream (ES) data, and then replaces all packets associated with a detected video stream with NULL packets.
