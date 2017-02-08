### CPVRTimerType Errors in Kodi Log

Viewing the Kodi log file will expose CPVRTimerType errors similar to the following:

> CPVRTimerType::CreateFromAttributes unable to resolve timer type (0x1, 0xa, ...

These are expected as this PVR Client does not implement all of the possible timer types available in Kodi. Specifically this PVR Client does not implement "Manual" (time-based) Kodi timer types, which is the root cause of the error message.  The way the HDHomeRun DVR backend service currently works prevents scheduling a timer based on nothing more than a date and time, which would be required to implement the missing Manual timer types.