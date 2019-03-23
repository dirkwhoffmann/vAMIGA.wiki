Amiga PAL Video Output (to be continued)

- Each PAL frame consists of 625 raster lines (1, ..., 625).
- PAL outputs 50 half frames per second (interlacing).
- There are two types of half frames: long frames and short frames:
  - Long frames (odd lines) consist of 313 lines (lines 1, 3, 5, ..., 625)
  - Short frames (even lines) consist of 312 lines (lines 2,4,6, ..., 624)

Horizontal and vertical blanking area 

![Screen areas](http://www.dirkwhoffmann.de/vAMIGA/pics/screen.png)

DMA cycles and pixels: 

- In each DMA cycle, 4 hires pixels are drawn (or 2 (double sized) lores pixels).

Summary

- Visible horizontal DMA cycles: 189
- Visible vertical DMA cycles: 287

- Maximum horizontal pixels: 4 * 189 = 756
- Maximum vertical pixels: 2 * 287 (even frame + odd frame) = 574

According to http://www.retroplatform.com/kb/19-115, the maximum possible screen size that can be achieved in practice is 752 x 576 (PAL). 

TODO: Figure out where the discrepancy comes from, i.e., the missing two lines in my computation of the maximum number of vertical pixels. 

For the time being, I'm going to create a texture of size 756 * 576




