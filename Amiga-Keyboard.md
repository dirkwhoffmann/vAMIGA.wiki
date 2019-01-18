## Amiga Keyboards at a glance

There are multiple Amiga keyboards out there. They differ

  - in the overall layout (A1000 versus A500/A2000)
  - in the number and the physical shape of single keys
  
      - International keyboards have two keys more than the US keyboard. 
      - To get space for these keys, the return key and the left shift key are shrined.
  
  - The labels printed on the keycaps (US, German, Italien, French, etc.)

vAmiga will let the user choose a keyboard language in the hardware preferences. Hence, we need to provide four different virtual keyboard layout: 

A1000 US, A1000 International, A500/200 US, and A500/A2000 International
 
### Physical shapes of keys:

Amiga 500 US: 

Amiga 1000 US Keyboard:

         1 x 1 : Standard keys
      1.25 x 1 : Function keys, Ctrl, Alt, Amiga
      1.75 x 1 : Tab, Backspace
    1.25/2 x 2 : Return key (oddly shaped, 2 x 2 bounding box)
         2 x 1 :  Right shift, numpad 0, numpad enter 
       2.5 x 1 :  Left shift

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
           9 x 1 : Space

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
    200x200 : white (Amiga 1000 return key US) [oddly shaped]
    125x200 : white (Amiga 1000 return key Int.) [oddly shaped]
    225x200 : dark (Amiga 500/2000 return key US) [oddly shaped]
    150x200 : dark (Amiga 500/2000 return key Int.) [oddly shaped]
    100x200 : dark (A500 numpad enter)


### Mapping Mac key to Amiga keys 

The Mac keyboard is pretty similar to the Amiga keyboard, so it’s likely that we don’t need a symbolic key mapping as it is implemented in VirtualC64. Nor do we need a customizable positional keymaps. A hard-coded key code mapping  (Mac key codes -> Amiga key codes) should be sufficient. 

The user will be able to select a keyboard model (US, German, etc.) to emulate, but this will only affect the appearance of the virtual keyboard.

More precisely: If the user presses Y on a US keyboard or Z on a German keyboard, the Amiga key with code 0x15 is pressed. To make a Y appear in the Amiga, the keyboard layout has to be setup *inside* the Amiga (like on a real Amiga). 