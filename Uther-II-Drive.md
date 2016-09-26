Uther II Drive (U2D) is an [ADTPro Virtual Drive](http://adtpro.sourceforge.net/vdrive.html) client. The following table shows its relation to the [VSDRIVE](http://adtpro.sourceforge.net/vdrive.html#Serial) and the [VEDRIVE](http://adtpro.sourceforge.net/vdrive.html#Ethernet) clients coming with ADTPro:

|          |   Serial    | Ethernet |
|:--------:|:-----------:|:--------:|
| **Low**  | VSDRIVE.LOW | VEDRIVE  |
| **High** |   VSDRIVE   |   U2D    |

Meaning:  
**Low** - leaves Disk II driver intact, but consumes main memory  
**High** - overwrites the Disk II driver in ProDOS

Please note that U2D is (in contrast to VEDRIVE) not compatible with the LANceGS or the original Uthernet card. Rather it leverages the built-in TCP/IP stack of the Uthernet II card.