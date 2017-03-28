### Latest Versions
Please note that there are **two** sets of downloads listed below, the first set is for Kodi 16.1 "Jarvis", the second set is for Kodi 17.x "Krypton".  Attempting to install the Jarvis version into Krypton, or vice-versa, will cause Kodi to raise an error along the lines of "the dependency on xbmc.pvr version x.x.x could not be satisfied" when trying to install the add-on.

| Kodi Version | Platform | Version | Download |
| :--- | :--- | :--- | :--- |
| 16.1 "Jarvis" | Windows <sup>2</sup> | 1.0.4 | [zuki.pvr.hdhomerundvr-win32-jarvis-1.0.4.6282.zip](https://github.com/djp952/pvr.hdhomerundvr/releases/download/jarvis-1.0.4/zuki.pvr.hdhomerundvr-win32-jarvis-1.0.4.6282.zip) |
| 16.1 "Jarvis" | Linux i686 (32 bit) | 1.0.4 | [zuki.pvr.hdhomerundvr-linux-i686-jarvis-1.0.4.6282.zip](https://github.com/djp952/pvr.hdhomerundvr/releases/download/jarvis-1.0.4/zuki.pvr.hdhomerundvr-linux-i686-jarvis-1.0.4.6282.zip) |
| 16.1 "Jarvis" | Linux x86_64 (64 bit) | 1.0.4 | [zuki.pvr.hdhomerundvr-linux-x86_64-jarvis-1.0.4.6282.zip](https://github.com/djp952/pvr.hdhomerundvr/releases/download/jarvis-1.0.4/zuki.pvr.hdhomerundvr-linux-x86_64-jarvis-1.0.4.6282.zip) |
| 16.1 "Jarvis" | Android ARM (Experimental) | 1.0.4 | [zuki.pvr.hdhomerundvr-android-arm-jarvis-1.0.4.6282.zip](https://github.com/djp952/pvr.hdhomerundvr/releases/download/jarvis-1.0.4/zuki.pvr.hdhomerundvr-android-arm-jarvis-1.0.4.6282.zip) |
| 16.1 "Jarvis" | Android x86 (Experimental) | 1.0.4 | [zuki.pvr.hdhomerundvr-android-x86-jarvis-1.0.4.6282.zip](https://github.com/djp952/pvr.hdhomerundvr/releases/download/jarvis-1.0.4/zuki.pvr.hdhomerundvr-android-x86-jarvis-1.0.4.6282.zip) |
| 17.x "Krypton" | Windows <sup>2</sup><br>Windows Store | 1.0.4 | [zuki.pvr.hdhomerundvr-win32-krypton-1.0.4.6282.zip](https://github.com/djp952/pvr.hdhomerundvr/releases/download/krypton-1.0.4/zuki.pvr.hdhomerundvr-win32-krypton-1.0.4.6282.zip) |
| 17.x "Krypton" | Linux i686 (32 bit) | 1.0.4 | [zuki.pvr.hdhomerundvr-linux-i686-krypton-1.0.4.6282.zip](https://github.com/djp952/pvr.hdhomerundvr/releases/download/krypton-1.0.4/zuki.pvr.hdhomerundvr-linux-i686-krypton-1.0.4.6282.zip) |
| 17.x "Krypton" | Linux x86_64 (64 bit) | 1.0.4 | [zuki.pvr.hdhomerundvr-linux-x86_64-krypton-1.0.4.6282.zip](https://github.com/djp952/pvr.hdhomerundvr/releases/download/krypton-1.0.4/zuki.pvr.hdhomerundvr-linux-x86_64-krypton-1.0.4.6282.zip) |
| 17.x "Krypton" | Android ARM (Experimental) | 1.0.4 | [zuki.pvr.hdhomerundvr-android-arm-krypton-1.0.4.6282.zip](https://github.com/djp952/pvr.hdhomerundvr/releases/download/krypton-1.0.4/zuki.pvr.hdhomerundvr-android-arm-krypton-1.0.4.6282.zip) |
| 17.x "Krypton" | Android ARM64 (Experimental) | 1.0.4 | [zuki.pvr.hdhomerundvr-android-aarch64-krypton-1.0.4.6282.zip](https://github.com/djp952/pvr.hdhomerundvr/releases/download/krypton-1.0.4/zuki.pvr.hdhomerundvr-android-aarch64-krypton-1.0.4.6282.zip) |
| 17.x "Krypton" | Android x86 (Experimental) | 1.0.4 | [zuki.pvr.hdhomerundvr-android-x86-krypton-1.0.4.6282.zip](https://github.com/djp952/pvr.hdhomerundvr/releases/download/krypton-1.0.4/zuki.pvr.hdhomerundvr-android-x86-krypton-1.0.4.6282.zip) |
   
### Release History
**1.0.5 (2017.03.27)**
* Fix problem with legacy devices detected through HTTP discovery adding a phantom channel and skewing the lineups
* Add "Stream LiveTV channels directly from tuner device(s)" advanced option
* Remove Secure Sockets Layer (SSL) support -- unnecessary and potentially problematic for some Linux builds
* (Linux) Restrict exported symbols to prevent name collisions with shared libraries
         
[1.0.5 for Kodi 16.1 "Jarvis" platforms](https://github.com/djp952/pvr.hdhomerundvr/releases/tag/jarvis-1.0.5)   
[1.0.5 for Kodi 17.x "Krypton" platforms](https://github.com/djp952/pvr.hdhomerundvr/releases/tag/krypton-1.0.5)   

**1.0.4 (2017.03.14)**
* Add "Use network broadcast for device discovery" option
* Fix problem with Record Series and Record Once timers that overlap on an episode only exposing the Record Series Episode timer
* Fix problem where only one episode of a Record Series timer rule was being exposed as a timer
* Cancel discovery of extended (8 hour) Electronic Program Guide data when Kodi is exiting or the system is entering a sleep state
* Execute discovery tasks initiated through the PVR Client Specific settings asynchronously
      
[1.0.4 for Kodi 16.1 "Jarvis" platforms](https://github.com/djp952/pvr.hdhomerundvr/releases/tag/jarvis-1.0.4)   
[1.0.4 for Kodi 17.x "Krypton" platforms](https://github.com/djp952/pvr.hdhomerundvr/releases/tag/krypton-1.0.4)   

**1.0.3 (2017.03.05)**
* Add "SD Channels" channel group
* Use IPv4 specific backend discovery URLs (ipv4.my.hdhomerun.com)
* Resolve issue with SQLite database being locked during initialization of a new connection
      
[1.0.3 for Kodi 16.1 "Jarvis" platforms](https://github.com/djp952/pvr.hdhomerundvr/releases/tag/jarvis-1.0.3)   
[1.0.3 for Kodi 17.x "Krypton" platforms](https://github.com/djp952/pvr.hdhomerundvr/releases/tag/krypton-1.0.3)   

**1.0.2 (2017.02.26)**
* Add option to enable discovery of extended (8 hour) Electronic Program Guide data
* Update SQLite database engine to v3.17.0
* (Linux) Switch to statically linked OpenSSL (1.0.2k) and zlib (1.2.8) libraries for better system compatibility
* (Android) Initial release for Android ARM, ARM64 (Krypton only) and x86 devices. Experimental with known issues.
   
[1.0.2 for Kodi 16.1 "Jarvis" platforms](https://github.com/djp952/pvr.hdhomerundvr/releases/tag/jarvis-1.0.2)   
[1.0.2 for Kodi 17.x "Krypton" platforms](https://github.com/djp952/pvr.hdhomerundvr/releases/tag/krypton-1.0.2)   

**1.0.1 (2017.02.15)**
* Fix minor problem with one database table not being truncated at startup
* (Linux) Use older GNU C++ Compiler (g++ 4.9) for better system compatibility
   
[1.0.1 for Kodi 16.1 "Jarvis" platforms](https://github.com/djp952/pvr.hdhomerundvr/releases/tag/jarvis-1.0.1)   
[1.0.1 for Kodi 17.x "Krypton" platforms](https://github.com/djp952/pvr.hdhomerundvr/releases/tag/krypton-1.0.1)   

**1.0.0 (2017.02.10)**
* Initial Release for Windows, Linux i686 and Linux x86_64
   
[1.0.0 for Kodi 16.1 "Jarvis" platforms](https://github.com/djp952/pvr.hdhomerundvr/releases/tag/jarvis-1.0.0)   
[1.0.0 for Kodi 17.x "Krypton" platforms](https://github.com/djp952/pvr.hdhomerundvr/releases/tag/krypton-1.0.0)   

