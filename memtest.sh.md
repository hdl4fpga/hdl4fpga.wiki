to run memtest on hdl4fpga directory :

```
cd apps
make
TTY="serial device connected to the FPGA" SPEED="your selected baudrate" ./script/memtest.sh"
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