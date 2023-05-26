.. contents::
    :depth: 2

Description
===========

Generates data pattern, send it to FPGA to test Synchronous DRAM. Then The
program request the data sent and compares it against the original copy. if they
are equal print pass number with the *Pass* prefix word, and the corresponding
block's address in hexadecimal *Block@0x..*. The pass number indicates how many
times the same block address was written. Depending on the test pattern none
same address block would be written with same patter are the same. The coded
pattern on memtest.c is a 32 bits LFSR. If blocks don't match then a it stops
immediately and prints both data indicating which 32bit word fail along with the
address and block data read and written

Compiling
=========

Change directory to the repository code and run make

```
cd apps
make
```

Running
=======

There are two ways to connect to the FPGA according to the resource of your board
-. UART device
-. Ethernet connection

UART device
-----------

Set your UART's sped and device by using SPEED and TTY environment variables. By
default they are set to 3000000 and /dev/ttyUSB0 respectively. To change them for other
values you can run for example :

```
TTY="serial-to-fpga-device" SPEED="your-selected-speed" ./script/memtest.sh"
```

you'll see something like this

```
Pass 1, Block@0x00060400
Pass 1, Block@0x00060800
Pass 1, Block@0x00060c00
Pass 1, Block@0x00061000
Pass 1, Block@0x00061400
Pass 1, Block@0x00061800
Pass 1, Block@0x00061c00
Pass 1, Block@0x00062000
Pass 1, Block@0x00062400
```

if it fails you will see a dump and it stops inmediatly

```
Check failed : block address : 0x00000000 word address : 0x00000000 : missed : 0x000000ff : data read : 0xffffff00 : data written : 0xffffffff
*
ff ff ff ff ff ff ff dc ff ff 7f cd ff ff bf c5 
00 ff ff ff ff ff ff ff ff dc ff ff 7f cd ff ff 
```