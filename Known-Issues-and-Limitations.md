### Dynamically discovered channels will not have any Electronic Program Guide (EPG) data until Kodi is restarted
(Workaround Available)

The PVR Client regularly scans the available HDHomeRun devices for channel lineup changes.  When a new channel is discovered it will be added to the Kodi channel list and have an entry in the Electronic Program Guide (EPG), but there will be no data available in the EPG.  This situation also applies during Kodi startup, if new channels are discovered they will not have any EPG data (A workaround was put in place to specifically deal with the first time the PVR is started and the database is empty, however). There may also be a number of errors in the Kodi log along the lines of "invalid channel or channel doesn't have an EPG".

The problem is that when a channel is added to Kodi's database dynamically by the PVR Client (API: TriggerChannelUpdate), there is currently no means for Kodi to create the associated EPG constructs, necessitating a restart of the internal PVR Manager either by shutting down and restarting Kodi or clearing the PVR data through the PVR Settings interface.

To work around this issue, please shut down and restart Kodi after the new channel(s) have been detected and appear in the Kodi 'Channels' list. 

I looked into a number of different ways to fix the problem so that I could propose a change for the Kodi Team, but was unable to find any method that would have been low enough impact or be free of potential side-effects for them to consider for Kodi "Krypton".

### Recently added channels may not be available for Live TV streaming
(Workaround Available)

When a new channel has been discovered by the PVR Client, it may not be possible to access that channel for Live TV streaming right away.  This situation arises as a result of the HDHomeRun RECORD storage engine not knowing about the new channel yet.  All Live TV streams are routed through the HDHomeRun RECORD storage engine to provide the timeshifting and tuner device scheduling/sharing capabilities.

To work around this issue, just wait longer -- the HDHomeRun RECORD engine will eventually detect the new channel.  In my experience it usually only takes a few minutes for it to catch up with a channel lineup change.

In order to fully resolve this concern, I think that the HDHomeRun RECORD engine should make available its channel list rather than having the application discover the channels from the tuner devices directly, then there can be no discrepancies.  An alternative approach that I have considered is to completely drop channel lineup discovery and rely solely upon the channel information in the EPG data instead, but I have not looked into if the same discrepancy can occur.

### CPVRTimerType errors in Kodi log
(Won't Fix)

Viewing the Kodi log file will expose CPVRTimerType errors similar to the following:

> CPVRTimerType::CreateFromAttributes unable to resolve timer type (0x1, 0xa, ...

These are expected as this PVR Client does not implement all of the possible timer types available in Kodi. Specifically this PVR Client does not implement "Manual" (time-based) Kodi timer types, which is the root cause of the error message.  The way the HDHomeRun DVR backend service currently works prevents scheduling a timer based on nothing more than a date and time, which would be required to implement the missing Manual timer types.

### PVR Client will not load on Ubuntu 14.04 LTS
(Workaround Available)

When installing the PVR Client on Kodi for Ubuntu 14.04 LTS (Jarvis or Krypton) the addon will fail to load.  Examination of the Kodi log file will indicate an error similar to the following:

> ERROR: Unable to load ... pvr.hdhomerundvr/zuki.pvr.hdhomerundvr.so, reason: /usr/lib/x86_64-linux-gnu/libstdc++.so.6: version `CXXABI_1.3.8' not found (required by ... pvr.hdhomerundvr/zuki.pvr.hdhomerundvr.so)

Ubuntu 14.04 LTS does not automatically update the GNU C/C++ runtime libraries beyond a revision that is older than required by this PVR Client.  To resolve this issue, you will need to install the updated libraries and restart Kodi (root access required).  Once updated, the addon can be enabled and used normally:

```
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install g++-4.9
```

### "Record Series Rule" appears as an option when selecting "Add Timer" from the EPG
(Won't fix - Kodi defect)

This is a defect in Kodi "Krypton" versions 17.1-17.3.  A change was submitted to and accepted by Team Kodi to resolve this issue moving forward.  There is no harm in selecting this option when it appears in the "Add Timer" EPG context menu, but it will execute a title search for the selected series as if it was selected from the generic "Add Timer" PVR menu rather than automatically selecting the series from the EPG.  It is recommended that only the "Record Series" and "Record Once" timer types be selected when using the EPG.

### (Windows) "Add Timer" appears to lock up or crashes Kodi on the first day of a month
(Won't fix - Kodi defect)

This is a defect in Kodi for Windows.  A change was submitted and accepted by Team Kodi to resolve this issue moving forward.  When "Add Timer" is executed on the first day of a month, an invalid date calculation takes place that attempts to subtract one from the current day, resulting in a value of zero and ultimately causing Kodi to loop and attempt to add thousands of years to the Timer Settings dialog(s) which is bad.  To work around this issue, wait until the second day of the month to add new Timers.  This defect affects all currently supported versions of Kodi (16.1-17.3).
