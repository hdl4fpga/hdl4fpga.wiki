.. contents::
    :depth: 2

Description
===========

Generates data pattern to test Synchronous DRAM core. The program sends the data
pattern block to FPGA, request the data sent from it and compares the data to
the original copy. if they match, it prints a pass number and the corresponding
block's address in hexadecimal.  If blocks don't match then it stops immediately
and prints both data, indicating which 32bit word failed along with the address
and block data read and written. The pass number indicates how many times the
same block address was written. Depending on the test pattern, none same
address block would be written with same pattern on each pass.

The coded pattern on
https://github.com/hdl4fpga/hdl4fpga/blob/dev/apps/src/memtest.c is a 32 bits
LFSR
 
Compiling
=========

Change directory to the repository code and run :

```
cd apps
make
```

Running
=======

There are two ways to connect to the FPGA according to the resource of your board:

- UART device
- Ethernet connection

UART device
-----------

Set your UART's speed and device by using SPEED and TTY environment variables.
By default they are set to 3000000 and /dev/ttyUSB0 respectively. Set them
to your values if they are different. Example :

```
TTY="serial-to-fpga-device" SPEED="your-selected-speed" ./script/memtest.sh"
```

Ethernet device
---------------

Set the HOST environment variable to the IP address assigned to the device. Example :

```
HOST="fpga-ipaddress" ./script/memtest.sh"
```

Logging
=======

if the blocks sent and requested matches, a log line with the corresponding
matching block address is printed.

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

if it fails, a dump is written and it stops immediately. A log is printed with
the block address, the word address the missed bits, what was the word read and
the word expected to be written. Along, a dump of both blocks is printed line by
line with and ***** indicating which line has the wrong word.

```
Check failed : block address : 0x00000000 word address : 0x00000000 : missed : 0x000000ff : data read : 0xffffff00 : data written : 0xffffffff
*
ff ff ff ff ff ff ff dc ff ff 7f cd ff ff bf c5 
00 00 00 02 ff ff ff ff ff ff ff dc ff ff 7f cd 

ff ff df c1 ff ff ef c3 ff ff f7 c2 ff ff 7b c2 
ff ff bf c5 ff ff df c1 ff ff ef c3 ff ff f7 c2 

ff ff 3d c2 ff ff 1e c2 ff 7f 0f c2 ff bf 07 c2 
ff ff 7b c2 ff ff 3d c2 ff ff 1e c2 ff 7f 0f c2 

ff df 03 c2 ff ef 01 c2 ff f7 00 c2 ff 7b 00 c2 
ff bf 07 c2 ff df 03 c2 ff ef 01 c2 ff f7 00 c2 

ff 3d 00 c2 ff 1e 00 c2 7f 0f 00 c2 bf 07 00 c2 
ff 7b 00 c2 ff 3d 00 c2 ff 1e 00 c2 7f 0f 00 c2 

df 03 00 c2 ef 01 00 c2 f7 00 00 c2 7b 00 00 c2 
bf 07 00 c2 df 03 00 c2 ef 01 00 c2 f7 00 00 c2 

3d 00 00 c2 1e 00 00 c2 0f 00 00 61 07 00 80 93 
7b 00 00 c2 3d 00 00 c2 1e 00 00 c2 0f 00 00 61 

```