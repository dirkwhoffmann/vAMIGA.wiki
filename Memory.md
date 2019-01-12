Memory layout of the A500/A1000/A2000 (1 page = 64 KB):

    ------------------------------------------------
    $000000  Chip Ram (A500/A1000/A2000)
    $03FFFF  (4 pages, 256 KB)
    ------------------------------------------------
    $040000  Chip ram (A500/A2000)
    $07FFFF  (4 pages, 256 KB)
    ------------------------------------------------
    $080000  Chip ram (mirrored)
    $1FFFFF  (24 pages, 768 KB)
    ------------------------------------------------
    $200000  Fast Ram (via expansion port)
    $9FFFFF  (up to 128 pages, 8 MB)
    ------------------------------------------------
    $A00000  CIA area
    $BFFFFF  (32 pages, 2 MB)
    ------------------------------------------------
    $C00000  Slow Ram (RAM in trap-door on A500)
    $C7FFFF  (8 pages, 512 KB)
    ------------------------------------------------
    $C80000  Unmapped
    $DBFFFF  (20 pages, 1280 KB)
    ------------------------------------------------
    $DC0000  Real-time clock area
    $DEFFFF  (3 pages,  192 KB) 
    ------------------------------------------------
    $DF0000  Custom chips
    $DFFFFF  (1 page,  64 KB) 
    ------------------------------------------------
    $E00000  Unmapped
    $E7FFFF  (8 pages,  512 KB) 
    ------------------------------------------------
    $E80000  Unmapped (reserved for expansion slots)
    $EFFFFF  (8 pages,  512 KB) 
    ------------------------------------------------
    $F00000  Unmapped (reserved for Rom modules)
    $F7FFFF  (8 pages, 512 KB) 
    ------------------------------------------------
    $F80000  Mirror of Kickstart Rom
    $FBFFFF  (4 pages, 256 KB)
    ------------------------------------------------
    $FC0000  Kickstart Rom
    $FFFFFF  (4 pages, 256 KB)


- Gary has a port line called OVL which allows to blend in $F80000 - $FFFFFF over $000000 - $7FFFFF. The OVL line is driven by port PA0 of CIA A. PA0 is 1 on startup (ROM is blended in) to make sure the CPU finds the proper startup vector. 

- Amiga 1000: Instead of a (Kickstart) ROM, there is a WOM (Write Once Memory). On reset, the WOM is writable and blended in at $FC0000.In $F80000 — $FBFFFF (which is where the PC startup vector comes from), a special Boot ROM is blended it. If a write-access happens into the Boot Rom space, the WOM locks and is no longer writable.

Overall, this means we have to distinguish the following memory types (peek sources / poke targets): 

    MEM_UNMAPPED
    MEM_ROM
    MEM_WOM
    MEM_CHIP
    MEM_FAST
    MEM_SLOW
    MEM_CIA
    MEM_RTC
    MEM_CUSTOM
