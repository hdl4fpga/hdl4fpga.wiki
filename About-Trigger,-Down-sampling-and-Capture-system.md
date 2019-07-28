The time compressing system
===========================

The downsampler system is puzzle one. The simple way to implement it is to discard as many samples as it is needed till users see as much time as they need to understand what is happening. The problem with this approach is that everything is going to work fine while the input signal is bandwidth limited when it's compared to the sampling rate that the downsampler is providing and it will be pretty much similar to a CRT scope one.

But if the swept control is set beyond the bandwidth of the signal to see a longer time, there is going to be aliasing when the discarding downsampler system is used, and a lot of important signal details such as glitches will be lost; while you can still see those details clearly on a CRT system. The issue is that on CRT systems the bandwidth is not reduced but the time is compressed, while in a simple discarding downsampler system the signal is supposed to be bandwidth limited. Limiting the bandwidth of the signal is not an option as glitches will dissapear  

To get a similar behavior, the downsampler should choose the maximum and minimum of the sample set for the time period that is going to be reduced, and the trace system should draw a vertical segment according to those values.

This leads to some major changes:

- The trace system now always gets two postition y0 and y1, those are the line vertices.
- The downsampler should tell the capture system if it is downsampling. When it isn't, y0 and y1 should be composed by the former and latter sample. In this way, the capture system doesn't halve the storage size of samples.
- The capture system is responsible to send the the correct vertical vertices when the downsampling is off.

## Glitches

### No compressing picture
 
[[https://github.com/hdl4fpga/hdl4fpga/blob/master/doc/wiki/images/nodownsampling.jpg|alt=nodownsampling]]

### Compressing by two

Pay attention to middle glicth. It could still be appreciated its form

[[https://github.com/hdl4fpga/hdl4fpga/blob/master/doc/wiki/images/downsamplingby2.jpg|alt=downsamplingby2]]

### Compressing by much

No glitch is lost

[[https://github.com/hdl4fpga/hdl4fpga/blob/master/doc/wiki/images/bymuch.jpg|alt=bymuch]]

## Sine wave

### No compressing picture

[[https://github.com/hdl4fpga/hdl4fpga/blob/master/doc/wiki/images/sinnodownsampling.jpg|alt=sinnodownsampling]]

### Compressing by much
No aliasing can be appreciated

[[https://github.com/hdl4fpga/hdl4fpga/blob/master/doc/wiki/images/sinbymuch.jpg|alt=sinbymuch]]

### Compressing by lot

Only maximum and minimun can be seen as it happens on CRT system. No aliasing


[[https://github.com/hdl4fpga/hdl4fpga/blob/master/doc/wiki/images/sinbyalot.jpg|alt=sinbyalot]]
