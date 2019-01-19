## Amiga Keyboards at a glance

There are multiple Amiga keyboards out there. They differ

  - in their overall design (A1000 versus A500/A2000)
  - in the number and and the physical shape of keys
  
    - US and UK Amigas have an ANSI like keyboard

      - 89 keys (A1000) or 94 keys (A500 / A2000)

    - International Amiga have an ISO like keyboard

      - 91 keys (A1000) or 96 keys (A500 / A2000)
      - To get space for these keys, the return key and the left shift key are shrined.
  
  - in the printed keycap labels 

      - Labels are language specific 
      - English, German, Italian, ...

vAmiga will let the user choose a keyboard language in the hardware preferences which influences the appearance of the virtual keyboard. Four physical layouts will be provided: 

  - A1000 ANSI like
  - A1000 ISO like
  - A500 ANSI line (will be used for the A2000, too)
  - A500 ISO like (will be used for the A2000, too)
 
### Physical key shapes:

Amiga 500 US: 

Amiga 1000 US Keyboard:

         1 x 1 : Standard keys
      1.25 x 1 : Function keys, Ctrl, Alt, Amiga
      1.75 x 1 : Tab, Backspace
    1.25/2 x 2 : Return key (oddly shaped, 2 x 2 bounding box)
         2 x 1 : Right shift, numpad 0, numpad enter 
       2.5 x 1 : Left shift
       7.5 x 1 : Space bar 

Consistency check (width of each row in the main section): 

    1.25 + 13 + 1.75 = 16
    1.75 + 12 + 1.25 + 1 = 16
    13 + 2 + 1  = 16
    2.5 + 10 + 2 + 2 = 16.5

Amiga 1000 International Keyboard:

Differences to US model:

  - Left shift is 1.5 x 1
  - Return key is 1.25/1 x 2


Amiga 500/2000 US keyboard: 

           1 x 1 : Standard keys
        1.25 x 1 : Function keys, Ctrl, Alt, Amiga
         1.5 x 1 : Del, Help, tilde
        2.75 x 1 : Left shift
           2 x 1 : Tab
         2.5 x 1 : Right shift
    1.5/2.25 x 2 : Return key
           1 x 2 : Num pad enter
           9 x 1 : Space bar

Consistency check (width of each row in the main section): 

    1.5 + 14 = 15.5
    2 + 12 + 1.5 = 15.5
    1.25 + 13 + 1.25 = 15.5. 
    2.75 + 10 + 2.75 = 15.5

Amiga 500/2000 International Keyboard:

Differences to US model:

  - Left shift is 1.75 x 1
  - Return key is 1.5/1.25 x 2


For drawing key images, vAmiga must provide the following background images:

    100x100 : white and dark
    125x100 : white and dark
    150x100 : dark
    175x100 : white and dark
    200x100 : white and dark
    250x100 : white and dark
    275x100 : dark
    200x200 : white (A1000 return key US) [oddly shaped]
    125x200 : white (A1000 return key Int.) [oddly shaped]
    225x200 : dark (A500 return key US) [oddly shaped]
    150x200 : dark (A500 return key Int.) [oddly shaped]
    100x200 : dark (A500 keypad enter)
    750x100 : white (A1000 space bar) 
    900x100 : white (A1000 space bar) 


### Mapping Mac key to Amiga keys 

The Mac keyboard is pretty similar to the Amiga keyboard, so it’s likely that we don’t need a symbolic key mapping (as it was needed in VirtualC64). Nor do we need a customizable positional keymaps. A hard-coded key code mapping  (Mac key codes -> Amiga key codes) will be sufficient. 

Impact of the hard-coded key map: If the user presses Y on a US keyboard or Z on a German keyboard, the Amiga key with code 0x15 is pressed. No translation takes place. I think this fits well with the Amiga, because the Workbench allows to configure the keyboard itself. Hence, the translation takes place inside the virtual Amiga and not inside the emulator (as it had to be the case in VirtualC64). Hence, to make a Y appear, the keyboard layout has to be setup *inside* the Amiga to the keyboard type of the host machine (your Mac). 