### Some emulator relevant details about the Amiga keyboard: 

- The Amiga keyboard is connected serially via two lines called _KBDATA and _KBCLOCK.
  - _KBDATA is connected to the SP-pin (serial input) of CIA A.
  - _KBCLOCK is connected to the CNT-pin (count) of CIA A.

- When a key is pressed or released, the following actions take place:
  - The keyboards writes a data bit to _KBDATA and holds down _KBCLOCK for 20 msec. 
  - After that, _KBCLOCK is released for 40 msec.
  - After transmitting 8 bits, the Amiga is supposed to hold down _KBDATA for 75 msec to acknowledge the transmission.
- Values are transmitted in rotated order (6-5-4-3-2-1-0-7). Bit 7 is the KEYup/down flag (0 = key pressed, 1 = key released). Note that _KDATA is low active. Hence, 1 is transmitted as a 0 and vice versa.
- When CAPS LOCK is pressed the first time, no KEYup code is transmitted. When it is pressed a second time, no KEYdown code is transmitted. 
- There a some special key codes:   
  
      $F9: Invalidate last transmission
      $FA: key buffer is full 
      $FC: Failed self-test 
      $FD: Notifies the Amiga that those keys are now transmitted which were pressed on power-up.
       $FE: End of the transmission that was initiated by $FD.

- Pressing both Amiga keys plus CTRL, the keyboard controller grounds _KBCLOCK for about 0.5 sec which triggers some special reset logic on the Amiga board. Above we stated that _KBCLOCK is connected to the CNT-pin of CIA-A. This means that a reset can be triggered software-wise by grounding the CNT-pin for a long enough time. 

Conclusion:  Emulating the Amiga keyboard is considerably more difficult than emulating  the C64 keyboard (but of course doable). 

**Warning: The Amiga keyboard makes use of the CIA's serial shift register. This register is not uses by the C64 and it's implementation in VirtualC64 might not be correct.**
