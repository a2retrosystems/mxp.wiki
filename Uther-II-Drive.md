###Overview

Uther II Drive (U2D) is an [ADTPro Virtual Drive](http://adtpro.sourceforge.net/vdrive.html) client. The following table shows its relation to the [VSDRIVE](http://adtpro.sourceforge.net/vdrive.html#Serial) and the [VEDRIVE](http://adtpro.sourceforge.net/vdrive.html#Ethernet) clients coming with ADTPro:

|          |   Serial    | Ethernet |
|:--------:|:-----------:|:--------:|
| **Low**  | VSDRIVE.LOW | VEDRIVE  |
| **High** |   VSDRIVE   |   U2D    |

Meaning:  
**Low** - leaves Disk II driver intact, but consumes main memory  
**High** - overwrites the Disk II driver in ProDOS

Please note that **U2D** is (in contrast to **VEDRIVE**) not compatible with the LANceGS or the original Uthernet card. Rather it leverages the built-in TCP/IP stack of the Uthernet II card.

###Files

**U2D** - the U2D installer/uninstaller (intended to be run from BASIC.SYSTEM)  
**U2D.SYSTEM** - a (tiny) starter for U2D (intended to be run from a ProDOS selector)  
**U2D.SETUP** - a (simple) BASIC program to create a U2D configuration file  
**U2D.CONFIG** - a U2D configuration file created by U2D.SETUP

###Operation

First of all you need to run **U2D.SETUP** to create a configuration file. You will be asked for:
* the slot the Uthernet II card is in
* the DNS name or IPv4 address of the ADTPro server
* you preference on audio feedback (a click for every 512 byte block read or written)

Then run **U2D** (or **U2D.SYSTEM**) to install Uther II Drive. It will:
* get an IP address via DHCP
* resolve a DNS name of the ADTPro server
* detect all Disk II drives connected to ProDOS and disconnect them
* connect the two ADTPro virtual hard drives as **S1,D1** and **S1,D2**

When you're done with Uther II Drive just run **U2D** again to uninstall it. That will:
* reload the Disk II driver from the file **PRODOS**
* disconnect the two ADTPro virtual hard drives
* reconnect all devices disconnected by Uther II Drive

###Notes

Uther II Drive places the virtual hard drives at the end of the ProDOS device table just before the **/RAM** device (if present). This way:
* programs intending to disconnect **/RAM** but only looking for it at the end of the device table still find it there
* ProDOS volumes are searched from fast devices to slow devices (**/RAM** > virtual hard drives > real drives)

If **U2D** was run via **U2D.SYSTEM** and there was an error detected then you will be asked to press a key before you are returned to the ProDOS selector. Hence if **U2D.SYSTEM** just flickers the screen then everything is supposed to have worked just fine.

Uther II Drive file reads are - independently from the current ProDOS prefix - always done in the same ProDOS directory the reader is located in:
* **U2D.SYSTEM** reads **U2D**
* **U2D** reads **U2D.CONFIG**
* **U2D** reads **PRODOS**

Uninstalling Uther II Drive requires at least ProDOS 1.8.
