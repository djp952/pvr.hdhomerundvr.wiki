###Dynamically discovered channels will not have any Electronic Program Guide (EPG) data until Kodi is restarted
(Workaround Available)

The PVR Client regularly scans the available HDHomeRun devices for channel lineup changes.  When a new channel is discovered it will be added to the Kodi channel list and have an entry in the Electronic Program Guide (EPG), but there will be no data available in the EPG.  This situation also applies during Kodi startup, if new channels are discovered they will not have any EPG data (A workaround was put in place to specifically deal with the first time the PVR is started and the database is empty, however). There may also be a number of errors in the Kodi log along the lines of "invalid channel or channel doesn't have an EPG".

The problem is that when a channel is added to Kodi's database dynamically by the PVR Client (API: TriggerChannelUpdate), there is currently no means for Kodi to create the associated EPG constructs, necessitating a restart of the internal PVR Manager either by shutting down and restarting Kodi or clearing the PVR data through the PVR Settings interface.

To work around this issue, please shut down and restart Kodi after the new channel(s) have been detected and appear in the Kodi 'Channels' list. 

I looked into a number of different ways to fix the problem so that I could propose a change for the Kodi Team, but was unable to find any method that would have been low enough impact or be free of potential side-effects for them to consider for Kodi "Krypton".

###Recently added channels may not be available for Live TV streaming
(Workaround Available)

When a new channel has been discovered by the PVR Client, it may not be possible to access that channel for Live TV streaming right away.  This situation arises as a result of the HDHomeRun RECORD storage engine not knowing about the new channel yet.  All Live TV streams are routed through the HDHomeRun RECORD storage engine to provide the timeshifting and tuner device scheduling/sharing capabilities.

To work around this issue, just wait longer -- the HDHomeRun RECORD engine will eventually detect the new channel.  In my experience it usually only takes a few minutes for it to catch up with a channel lineup change.

In order to fully resolve this concern, I think that the HDHomeRun RECORD engine should make available its channel list rather than having the application discover the channels from the tuner devices directly, then there can be no discrepancies.  An alternative approach that I have considered is to completely drop channel lineup discovery and rely solely upon the channel information in the EPG data instead, but I have not looked into if the same discrepancy can occur.

###Message "An unexpected error occurred" when adding a Record Series Rule by name search
(Known Issue)

When adding a Record Series Rule by title search (see [How-To](https://github.com/djp952/pvr.hdhomerundvr/wiki/How-To#schedule-a-series-to-record-that-isntin-the-current-electronic-program-guide-epg)) an "Unexpected error occurred" message may be returned.  This means that the provided title could not be matched to a series, preventing the Timer Rule from being added.  An appropriate message will be written into the Kodi log file, but there is currently no way to tell Kodi "Can't do that" rather than "A bad thing happened", which is what causes the pop-up message.

###Occasional minor audio pops or pixilation when starting a Live TV stream
(Mitigated)

There is an occasional concern I noticed when starting a Live TV stream where there may be some minor audio pops or pixilation that lasts for a couple seconds.  The underlying problem is that the internal PVR Client stream buffer becomes exhausted and cannot fully satisfy a read request from Kodi.  To combat this, when starting a new Live TV stream I delay returning any data to Kodi until after the first chunk of data has actually been received from the HDHomeRun RECORD engine.  This causes Kodi to briefly show the "wait" spinner, but seems to have generally alleviated the problem.

If you run into this often enough for it to be a concern, let me know -- I can add an optional setting to indicate either an additional delay or require a certain amount of buffering to occur when starting a new stream.  My concern with this approach is that if the local network or the HDHomeRun RECORD engine (or this code) is incapable of delivering the data fast enough to maintain the stream buffer now, I don't think adding a little delay is going to do much good.

###CPVRTimerType errors in Kodi log
(Won't Fix)

Viewing the Kodi log file will expose CPVRTimerType errors similar to the following:

> CPVRTimerType::CreateFromAttributes unable to resolve timer type (0x1, 0xa, ...

These are expected as this PVR Client does not implement all of the possible timer types available in Kodi. Specifically this PVR Client does not implement "Manual" (time-based) Kodi timer types, which is the root cause of the error message.  The way the HDHomeRun DVR backend service currently works prevents scheduling a timer based on nothing more than a date and time, which would be required to implement the missing Manual timer types.