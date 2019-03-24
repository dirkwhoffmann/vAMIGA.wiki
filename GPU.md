Current architecture of the GPU pipeline:

![GPU](http://www.dirkwhoffmann.de/vAMIGA/pics/GPU2.png)

Emulating the Amiga requires a different GPU pipeline than the one used in VirtualC64. This has the following implications: 

- It won't be possible to take screenshots in low resolution (simply because there is no low resolution emulator texture). Only the upscaled texture can be saved. 

- The 4x upscaler will go away, because it would require a  4096 x 4096 texture and most likely a lot of computation power.