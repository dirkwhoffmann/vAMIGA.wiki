If there's one thing I've learned as a software developer, it's to keep a software system running at all times. But how can this be achieved in the case of a transition from a C64 emulator to an Amiga emulator? Of course it is not possible to create a real hybrid of both machines that does meaningful stuff. 

So here is the plan: 

1. In the first step VirtualC64 is being modified with regard to the design decisions taken (single-window app, no drawers etc.).

2. In the second step the existing C64 will be equipped with an Amiga memory (RAM, ROM) and a 68000 CPU. At first these components run parallel to the C64.

3. In the third step, the 6502 debugger is replaced by a 68000 debugger, which allows single stepping through the first kickstart lines. 

4. In the fourth step the Amiga OCS (Amiga Custom Chip Set) is added as stubs, approximately in the functionality of UAE 0.1 (which is easily readable code). As soon as this is working, the emulator should run as far as UAE 0.1 did, that is to draw the kickstart graphics with the hand holding the Workbench disk. When this is achieved with the new emulator, the graphics output can be taken over by the Amiga core and the C64 is no longer needed to keep the graphics components of the GUI "alive". 

5. In the fifth step the C64 components are removed and the Amiga OCS is ported in all detail from AES or UAE. 

If everything works out, the new emulator will be a reimplemented variant of the AES/UAE A500/A1000/A2000 core that fits well into the existing VirtualC64 code architecture. 

Technically, my proposed approach is a bottom-up approach, i.e. adding components by components. Another possibility would be a top-down approach. One could try to incorporate some UAE variant and then make changes. If the UAE were designed like the Musashi 68k emulator, I'd take that approach, but the UAE seems to be a large monolithic, rarely documented software core that has aged and grown over the years, so I'm pretty sure I wouldn't succeed that way.
