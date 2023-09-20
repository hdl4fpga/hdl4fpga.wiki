.. _Imagemagick: http://imagemagick.org
.. _ULX3S: http://radiona.org/ulx3s
.. _hdl4fpga: https://github.com/hdl4fpga/hdl4fpga

..
  Preformatted image sample

.. _train800x600xrgb32-1280B.raw:   img/app_graphics/train800x600xrgb32-1280B.raw
.. _train800x600xrgb24-1280B.raw:   img/app_graphics/train800x600xrgb24-1280B.raw
.. _train1280x720xrgb32-1280B.raw:  img/app_graphics/train1280x720xrgb32-1280B.raw
.. _train1920x1080xrgb32-1280B.raw: img/app_graphics/train1920x1080xrgb32-1280B.raw
.. _train2560x1440xrgb24-1280B.raw: img/app_graphics/train2560x1440xrgb24-1280B.raw

.. contents:: 
   :depth: 2

Description
===========

Graphics displays an image stored in the kit's DRAM to its HDMI. The image is stored
through **SIO**, the serial input/output interface with error control. 

ULX3S_ kit
==========

The Lattice Diamond project can be found `here
<https://github.com/hdl4fpga/hdl4fpga/tree/dev/boards/ULX3S/diamond>`_. Prebuilt
bitfiles are below along with preformatted raw image sample. **SDRAM clock
divided by two** is monitored on J2 GN27 and GP27 PCB silkscreen **J2 27**.
Connector pins are J2:35 and J2:36 respectively 

Download prebuilt bitfile and the corresponding raw image file
--------------------------------------------------------------

.. _LFE5U12F6C-SDRAM133MHz-UART3MBd-HDMI800x600x32bpp.bit: bitfiles/LFE5U12F6C-SDRAM133MHz-UART3MBd-HDMI800x600x32bpp.bit
.. _LFE5U12F6C-SDRAM166MHz-UART3MBd-HDMI720px32bpp.bit:    bitfiles/LFE5U12F6C-SDRAM166MHz-UART3MBd-HDMI720px32bpp.bit
.. _LFE5U12F6C-SDRAM166MHz-UART3MBd-HDMI1080p30x32bpp.bit: bitfiles/LFE5U12F6C-SDRAM166MHz-UART3MBd-HDMI1080p30x32bpp.bit
.. _LFE5U12F8C-SDRAM200MHz-UART3MBd-HDMI1080p30x32bpp.bit: bitfiles/LFE5U12F8C-SDRAM200MHz-UART3MBd-HDMI1080p30x32bpp.bit
.. _LFE5U12F8C-SDRAM250MHz-UART3MBd-HDMI1080p30x32bpp.bit: bitfiles/LFE5U12F8C-SDRAM250MHz-UART3MBd-HDMI1080p30x32bpp.bit
.. _LFE5U12F8C-SDRAM225MHz-UART3MBd-HDMI1440p30x24bpp.bit: bitfiles/LFE5U12F8C-SDRAM225MHz-UART3MBd-HDMI1440p30x24bpp.bit
.. _LFE5U12F8C-SDRAM225MHz-USBFS-HDMI800x600x24bpp.bit:    bitfiles/LFE5U12F8C-SDRAM225MHz-USBFS-HDMI800x600x24bpp.bit
.. _LFE5U12F8C-SDRAM225MHz-USBFS-HDMI1440p30x24bpp.bit:    bitfiles/LFE5U12F8C-SDRAM225MHz-USBFS-HDMI1440p30x24bpp.bit
.. _LFE5U85F8C-SDRAM200MHz-USBFS-HDMI800x600x24bpp.bit:    bitfiles/LFE5U12F8C-SDRAM225MHz-USBFS-HDMI800x600x24bpp.bit

+----------------------------------------------------------+-----------------------------------+
| 12F UART Bitfile                                         | Raw image                         |
+==========================================================+===================================+
| `LFE5U12F6C-SDRAM133MHz-UART3MBd-HDMI800x600x32bpp.bit`_ | `train800x600xrgb32-1280B.raw`_   |
+----------------------------------------------------------+-----------------------------------+
| `LFE5U12F6C-SDRAM166MHz-UART3MBd-HDMI720px32bpp.bit`_    | `train1280x720xrgb32-1280B.raw`_  |
+----------------------------------------------------------+-----------------------------------+
| `LFE5U12F6C-SDRAM166MHz-UART3MBd-HDMI1080p30x32bpp.bit`_ | `train1920x1080xrgb32-1280B.raw`_ |
+----------------------------------------------------------+-----------------------------------+
| `LFE5U12F8C-SDRAM200MHz-UART3MBd-HDMI1080p30x32bpp.bit`_ | `train1920x1080xrgb32-1280B.raw`_ |
+----------------------------------------------------------+-----------------------------------+
| `LFE5U12F8C-SDRAM250MHz-UART3MBd-HDMI1080p30x32bpp.bit`_ | `train1920x1080xrgb32-1280B.raw`_ |
+----------------------------------------------------------+-----------------------------------+
| `LFE5U12F8C-SDRAM225MHz-UART3MBd-HDMI1440p30x24bpp.bit`_ | `train2560x1440xrgb24-1280B.raw`_ |
+----------------------------------------------------------+-----------------------------------+


+-------------------------------------------------------+-----------------------------------+
| 12F USB Bitfile                                       | Raw image                         |
+=======================================================+===================================+
| `LFE5U12F8C-SDRAM225MHz-USBFS-HDMI800x600x24bpp.bit`_ | `train800x600xrgb24-1280B.raw`_   |
+-------------------------------------------------------+-----------------------------------+
| `LFE5U12F8C-SDRAM225MHz-USBFS-HDMI1440p30x24bpp.bit`_ | `train2560x1440xrgb24-1280B.raw`_ |
+-------------------------------------------------------+-----------------------------------+

+-------------------------------------------------------+---------------------------------+
| 85F USB Bitfile                                       | Raw image                       |
+=======================================================+=================================+
| `LFE5U85F8C-SDRAM200MHz-USBFS-HDMI800x600x24bpp.bit`_ | `train800x600xrgb24-1280B.raw`_ |
+-------------------------------------------------------+---------------------------------+

U*NIX
=====

Programming the bitfile
-----------------------

Follow the instruction on https://github.com/emard/ulx3s-bin to upload bitfiles
into the kit.  A binary version of *ujprog* for *Linux* can be found here :
https://github.com/emard/ulx3s-bin/blob/master/usb-jtag/linux-amd64/ujprog.
Some examples below :

- 12F UART 3000000Bd 800x600x60

  .. code-block::

        ujprog LFE5U12F6C-SDRAM133MHz-UART3MBd-HDMI800x600x32bpp.bit

- 12F USB 2560x1440p30

  .. code-block::

        ujprog LFE5U12F8C-SDRAM225MHz-USBFS-HDMI1440p30x24bpp.bit

Prepare the software
--------------------

- Set the working directory and make programs
  
  Download the code https://github.com/hdl4fpga/hdl4fpga.git, change to directory *./apps* and run:
  
  .. code-block::
  
      make
  
Upload the image
----------------
  
- UART bitfile

  Set HOST, SPEED and TTY values as desired. No need to do that if your parameters are same as the default values. Default values match to serial port. Use the *export* command to set those that are needed. For exmaple *export TTY=/dev/ttyUSB1* to change the serial port value
  
  - **HOST**  : Hostname of the kit if Internet capable device is available. If it is unset, serial port is used instead. Default value is *unset*.
  - **TTY**   : Serial port device. Default value */dev/ttyUSB0*.
  - **SPEED** : Serial port speed. Default value *3MBds*.
  
  On directory *./apps*, run the following command according to your choice :
  
  - 12F UART 3000000Bd 800x600
  
    .. code-block::
  
        ./scripts/siocomm.sh < train800x600xrgb32-1280B.raw
  
- USB bitfile
  
  - 12F USB 1440p
  
    .. code-block::
  
        ./scripts/siocomm.sh -u 1234.abcd.01 < train2560x1440xrgb24-1280B.raw
  
The following image should be displayed progressively on the monitor : 
  
  [[/img/app_graphics/train.jpg|alt=train.jpg]]
  
Format and upload your own image
--------------------------------
  
- Download and install Imagemagick_
    
  Imagemagick_ is required by the scripts to convert *your_image.your_format* to a WIDTHxHEIGHT RGB888.
    
- Set the working directory to *./apps* and run according the downloaded bitfile
    
  - For **800x600**
    
    .. code-block::
    
        make
        BSIZE=1280 WIDTH=800 PIXEL=rgb32 ./scripts/img2siofmt.sh < *your_image.fmt* > myimage.raw
        ./scripts/siocomm.sh < myimage.raw
        
  - For **1080p**
    
    .. code-block::
    
        make
        BSIZE=1280 WIDTH=1920 PIXEL=rgb32 ./scripts/img2siofmt.sh < *your_image.fmt* > myimage.raw
        ./scripts/siocomm.sh < myimage.raw
     
Other command's documentation
=============================

scripts/img2siofmt.sh
---------------------

It uses Imagemagick_ to convert an image to raw data format that is required
by the application. WIDTH, PIXEL, WSIZE and BSIZE are parameters that can be
set. Their default values match to ULX3S_. Image is read from standard input
and processed data is written to standard output

- **WIDTH** : Image width size. Default value 800
- **PIXEL** : Pixel format. values : [ rgb565, rgb32, rgb24 ]. Default value rgb565
- **WSIZE** : Memory transfer word size. Default value 16 bits
- **BSIZE** : Block transfer size. Default value 4KB.

Example :

.. code-block::

    ./scripts/img2siofmt.sh < *your_image.ext* > *your_data.raw*

scripts/siocomm.sh
------------------

Send formatted data to the kit. HOST, SPEED and TTY can be set as desired.
Their default match for serial port. Data is read from standard input and sent
to the communication port.

- **HOST**  : Kit's hostname, if an Internet capable interface is available. If it is unset, serial port will be used instead. Default value is *unset*.
- **TTY**   : Serial port device. Default value */dev/ttyUSB0*.
- **SPEED** : Serial port speed. Default value *3MBds*.

Example :

.. code-block::

    ./scripts/siocomm.sh < *your_data.raw*


Windows
=======

- *Windows* can be found here https://github.com/emard/ulx3s-bin/tree/master/usb-jtag/win64mingw

- Minggw https://www.mingw-w64.org/downloads/ is required to compile the software in Windows
  
  - Windows

  .. code-block::
  
      mingw32-make
  