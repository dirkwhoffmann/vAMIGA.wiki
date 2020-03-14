How to install the Alpine9000 tool chain:

- Install `libpng`

`Brew install libpng`

- Install `vasm`

```
curl -OL http://sun.hasenbraten.de/vasm/release/vasm.tar.gz
tar zxfv vasm.tar.gz
cd vasm
make CPU=m68k SYNTAX=mot
cp vasmm68k_mot /usr/local/bin
```

- Install `vlink`

```
curl -OL http://sun.hasenbraten.de/vlink/release/vlink.tar.gz
tar zxfv vlink.tar.gz
cd vlink
make
cp vlink /usr/local/bin
```

- Install `NDK`

```
curl -OL http://www.haage-partner.de/download/AmigaOS/NDK39.lha
lha x NDK39.lha
sudo mkdir /usr/local/amiga
sudo mkdir /usr/local/amiga/vgcc
sudo mkdir /usr/local/amiga/vgcc/ndk
sudo mkdir /usr/local/amiga/vgcc/ndk/include
sudo mkdir /usr/local/amiga/vgcc/ndk/lib
sudo cp -r ndk_3.9/include/include_i/* /usr/local/amiga/vgcc/ndk/include
sudo cp -r ndk_3.9/include/include_h/* /usr/local/amiga/vgcc/ndk/include
sudo cp -r ndk_3.9/include/linker_libs/* /usr/local/amiga/vgcc/ndk/lib
```

