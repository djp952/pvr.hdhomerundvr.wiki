[[images/kodi-splash-jarvis.png]]

## Windows
| Platform | Arch | Version | Download |
| :---: | :---: | :---: | :--- |
| [[images/windows.svg]] | Win32 | 1.3.12 | [zuki.pvr.hdhomerundvr-windows-win32-jarvis-1.3.12.6972.zip](https://github.com/djp952/pvr.hdhomerundvr/releases/download/jarvis-1.3.12/zuki.pvr.hdhomerundvr-windows-win32-jarvis-1.3.12.6972.zip) |

## Android
> .ZIP-based addon packages are also available via [Releases page](https://github.com/djp952/pvr.hdhomerundvr/releases) <sup>1</sup>   

| Platform | Arch | Version | Download |
| :---: | :---: | :---: | :--- |
| [[images/android.svg]] | ARM | 1.3.12 | [kodi-16.1-zuki.pvr.hdhomerundvr-arm-1.3.12.6972.apk](https://github.com/djp952/pvr.hdhomerundvr/releases/download/jarvis-1.3.12/kodi-16.1-zuki.pvr.hdhomerundvr-arm-1.3.12.6972.apk) |
| [[images/android.svg]] | x86 | 1.3.12 | [kodi-16.1-zuki.pvr.hdhomerundvr-x86-1.3.12.6972.apk](https://github.com/djp952/pvr.hdhomerundvr/releases/download/jarvis-1.3.12/kodi-16.1-zuki.pvr.hdhomerundvr-x86-1.3.12.6972.apk) |

## GNU Linux
> Requires GCC 4.9 <sup>2</sup>   

| Platform | Arch | Version | Download |
| :---: | :---: | :---: | :--- |
| [[images/linux.svg]] | i686 | 1.3.12 | [zuki.pvr.hdhomerundvr-linux-i686-jarvis-1.3.12.6972.zip](https://github.com/djp952/pvr.hdhomerundvr/releases/download/jarvis-1.3.12/zuki.pvr.hdhomerundvr-linux-i686-jarvis-1.3.12.6972.zip) |
| [[images/linux.svg]] | x86_64 | 1.3.12 | [zuki.pvr.hdhomerundvr-linux-x86_64-jarvis-1.3.12.6972.zip](https://github.com/djp952/pvr.hdhomerundvr/releases/download/jarvis-1.3.12/zuki.pvr.hdhomerundvr-linux-x86_64-jarvis-1.3.12.6972.zip) |
| [[images/linux.svg]] | armel | 1.3.12 | [zuki.pvr.hdhomerundvr-linux-armel-jarvis-1.3.12.6972.zip](https://github.com/djp952/pvr.hdhomerundvr/releases/download/jarvis-1.3.12/zuki.pvr.hdhomerundvr-linux-armel-jarvis-1.3.12.6972.zip) |
| [[images/linux.svg]] | armhf | 1.3.12 | [zuki.pvr.hdhomerundvr-linux-armhf-jarvis-1.3.12.6972.zip](https://github.com/djp952/pvr.hdhomerundvr/releases/download/jarvis-1.3.12/zuki.pvr.hdhomerundvr-linux-armhf-jarvis-1.3.12.6972.zip) |
| [[images/linux.svg]] | aarch64 | 1.3.12 | [zuki.pvr.hdhomerundvr-linux-aarch64-jarvis-1.3.12.6972.zip](https://github.com/djp952/pvr.hdhomerundvr/releases/download/jarvis-1.3.12/zuki.pvr.hdhomerundvr-linux-aarch64-jarvis-1.3.12.6972.zip) |

## macOS
| Platform | Arch | Version | Download |
| :---: | :---: | :---: | :--- |
| [[images/macos.svg]] | x86_64 | 1.3.12 | [zuki.pvr.hdhomerundvr-osx-x86_64-jarvis-1.3.12.6972.zip](https://github.com/djp952/pvr.hdhomerundvr/releases/download/jarvis-1.3.12/zuki.pvr.hdhomerundvr-osx-x86_64-jarvis-1.3.12.6972.zip) |

## Raspberry Pi 2/3
> Raspbian Operating Systems only <sup>3</sup>   

| Platform | Arch | Version | Download |
| :---: | :---: | :---: | :--- |
| [[images/raspberrypi.svg]] | armhf | 1.3.12 | [zuki.pvr.hdhomerundvr-raspbian-armhf-jarvis-1.3.12.6972.zip](https://github.com/djp952/pvr.hdhomerundvr/releases/download/jarvis-1.3.12/zuki.pvr.hdhomerundvr-raspbian-armhf-jarvis-1.3.12.6972.zip) |

***

> <sup>1</sup> Kodi Jarvis on Android does not support automatic installation of binary addons via .ZIP-based addon package files. If root access to the device is available these packages can be installed manually. See [[Manual Installation on Android|Manual-Installation-On-Android]] for additional details.
   
> <sup>2</sup> Kodi Jarvis on GNU Linux requires GCC 4.8, this PVR has an additional requirement of GCC 4.9.  On Debian-based distributions like Ubuntu this support can be installed via the Advanced Package Tool (APT).  For example, on Ubuntu 14.04LTS the following commands can be used to install the GCC 4.9 package:   
> ```
> sudo add-apt-repository ppa:ubuntu-toolchain-r/test
> sudo apt-get update
> sudo apt-get install g++-4.9
> ```

> <sup>3</sup> This package is only valid for Raspbian Operating Systems (Jessie, Stretch, etc.).  For GNU Linux-based Kodi distributions on the Raspberry Pi such as LibreELEC or OSMC use an appropriate GNU Linux ARM package instead.  This will typically be the 'armhf' Architecture variant.