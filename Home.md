There are two modes to send commando to scopeio: packet mode and stream mode

Stream mode.

It is be used for asynchronous communication or when there is no end of packet. To send an end of packet in stream mode a null, 8 bit hex 0x00 should be sent. If a 0x00 has to be sent as data the escape character '\\', ascii 0x5c must be sent before.

Command

The command sequence is

regid : 8 bits

data size : 8 bits. the value should be size of dada minus -1

data : data size x 8 bits

example:

you want to send 0x0056 to the registerid 0x31

packet is 0x31 0x01 0x00 0x56


Registers description

Axis and scale

registerId 0x10
datasize : 3 
data 
axis_select:4
axis_scale:4
axis_offset:16

0x10 0x02 0x12 0x12 0x32

should select the axis 0x0, scale 0x2, an offset of 0x1232


Color

registerid : 0x11
datasize : 1 
data : 
palette_color :4
palette_id: 4

example send yellow(0x6) to palette_id 0x1

0x11 0x00 0x61


