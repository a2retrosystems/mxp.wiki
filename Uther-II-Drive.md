###Overview

Uther II Drive (U2D) is an [ADTPro Virtual Drive](http://adtpro.sourceforge.net/vdrive.html) client. The following table shows its relation to the [VSDRIVE](http://adtpro.sourceforge.net/vdrive.html#Serial) and the [VEDRIVE](http://adtpro.sourceforge.net/vdrive.html#Ethernet) clients coming with ADTPro:

|          |   Serial    | Ethernet |
|:--------:|:-----------:|:--------:|
| **Low**  | VSDRIVE.LOW | VEDRIVE  |
| **High** |   VSDRIVE   |   U2D    |

Meaning:  
**Low** - leaves Disk II driver intact, but consumes main memory  
**High** - overwrites the Disk II driver in ProDOS

Please note that U2D is (in contrast to VEDRIVE) not compatible with the LANceGS or the original Uthernet card. Rather it leverages the built-in TCP/IP stack of the Uthernet II card.

###Files

**U2D** - the U2D installer/uninstaller (intended to be run from BASIC.SYSTEM)  
**U2D.SYSTEM** - a (tiny) starter for U2D (intended to be run from a ProDOS selector)  
**U2D.SETUP** - a (simple) BASIC program to create a U2D configuration file  
**U2D.CONFIG** - a U2D configuration file created by U2D.SETUP

###Operation
