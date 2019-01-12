### Some emulator relevant details about the two CIA chips:

- The Amiga uses two chips of type MOS 8520. They differ from the 6526s (which are used in the C64) in a modified TOD. The TOD (which is basically a BCD counter) has been replaced by a standard 24-bit counter.

  - CIA A is the "odd CIA" (U7 on the A500 schematics). 
  - CIA B is the "even CIA" (U8 on the A500 schematics). 

- Because of the TOD replacement, I/O register 11 (0xB) is now "unused". SAE returns 0 when reading it. 

- The CIA clock inputs are connected to the E-line of the 68000 CPU. The E-line is a clock signal derived from the 68000 clock signal which runs at 1/10th the speed of the original clock. Hence, the CIAs run at a speed of 716 KHz on a PAL Amiga (slower than their C64 counterparts!).

- The CIAs communicate with the CPU in synchronous mode (via the _VPA and _VMA CPU lines). This works as follows: When an address in the range A00000 - BFFFFF is on the address bus, Gary pulls _VPA (Valid Peripheral Address) low. The CPU acknowledges this by grounding _VMA (Valid Memory Address). _VMA is connected to the _CS line of both CIAs and enables them. Before being fed into _CS, the signal is ORed with A12 (CIA A) or A13 (CIA B), respectively. Hence A12 needs to be low to address CIA A and A13 needs to be low to address CIA B. Overall this results in the following memory access patterns: 

      101- ---- ---0 rrrr ---- ---1 for CIA A    (rrrr = CIA register number)
      101- ---- --0- rrrr ---- ---0 for CIA B

  This means that both CIAs can be accessed at the same time. If a word access is performed inside the range A00000 - BFFFFF and A12 and A13 are both 0, the low byte will be read from CIA A and the high byte from CIA B. Example: 

      MOVE.W A00000,D0

   reads the PA register from both CIAs. PA of CIA A will be stored in the low-byte of D0 and PA of CIA B in the bits 9-15 of D0 (big-endian byte order!). 

   Examining the SAE source code reveals that this is indeed implemented this way: 

      function get16(addr) {
    		
    		var r = (addr & 0xf00) >> 8;  
        
    		switch ((addr >> 12) & 3) {
    			case 0:
    				...
    				cia_wait_pre(1 | 2);
    				v = (ReadCIAB(r) << 8) | ReadCIAA(r);
    				cia_wait_post(1 | 2, v);
    				break;

- The 24-bit counter (formerly TOD) is clocked by the TICK signal. TICK of CIA A is connected to VSYNC (hence clocking after each video frame on a PAL Amiga) whereas TICK of CIA B is connected to HSYNC (hence clocking after each video line). 
 
- Both interrupt lines are connected to Paula. CIA A drives INT2 and CIA B drives INT6.
