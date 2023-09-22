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

Graphics is a FPGA  application designed to showcase the capabilities of the
core library by displaying an image stored in the kit's DRAM through the HDMI
interface. The image is transmitted to the kit from a computer via one of the
communication interface available. Those are Ethernet, UART, or USB. The primary
objective of this application is to illustrate the utilization of multiple core
components, including but not limited to the DDR controller, DMA, DVI, Ethernet,
USB, and UART, in a cohesive and integrated manner.

Kits
====

ULX3S_
------

The documentation of ULX3S kit can be found at ULX3S_ .The Lattice Diamond
project to generate the bitfiles for it can be accessed by following the link
`here <https://github.com/hdl4fpga/hdl4fpga/tree/dev/boards/ULX3S/diamond>`_.
Prebuilt bitfiles are available below, along with a preformatted raw image
sample. To monitor the SDRAM clock, test points labeled J2 GN27 and GP27 are
provided. The labels are indicated on the PCB silkscreen at J2 27. The connector
pins associated with these test points are J2:35 and J2:36, respectively. Note
that the signal frequency that can be measured on the test points is the DRAM
clock divided by two. The kit comes with a builtin USB UART on interface US1.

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

Linux and U*NIXs
================

Programming the bitfile
-----------------------

Follow the instruction on https://github.com/emard/ulx3s-bin to upload bitfiles
into the kit.  For Linux users, a binary version of *ujprog* can be found at
this `location <https://github.com/emard/ulx3s-bin/blob/master/usb-jtag/linux-amd64/ujprog>`_.
Once the kit is connected to the computer through the USB interface labeled US1,
you can proceed with the bitfile upload

- 12F  800x600 UART 3MBd

  .. code-block::

    ujprog LFE5U12F6C-SDRAM133MHz-UART3MBd-HDMI800x600x32bpp.bit

- 12F 800x600 USB 

  .. code-block::

    ujprog LFE5U12F8C-SDRAM225MHz-USBFS-HDMI800x600x24bpp.bit

Prepare the software
--------------------

- Download the hdl4fpga repository code and make programs

  - Install `libusb <https://libusb.info/>`_ if it hasn't been installed on the system
  - Download the repository code https://github.com/hdl4fpga/hdl4fpga.git
  - Change to the *<hdl4fpga repository >/apps* directory
  - Run
  
  .. code-block::
  
    make
  
Upload the image
----------------
  
- UART bitfile

  Set HOST, SPEED and TTY values to upload the image. If the default values are
  already suitable for your setup, there's no need to change them. Use the
  *export* command to set those that are needed. An example to change the serial
  port value would be:

  .. code-block::

    export TTY=/dev/ttyUSB0
  
  - **HOST**   : Default value is *unset*. UART is used instead If it is unset. Hostname of the kit if Ethernet capable device is available.
  - **TTY**    : Default value */dev/ttyUSB0*. Serial port device.
  - **SPEED**  : Default value *3MBds*. Serial port speed.
  - **USBDEV** : Default value is *unset*. USB device

  On directory *<repository>/apps*, run the following command according to your choice :
    
  - 12F 800x600 UART 3MBd
    
    .. code-block::
    
      ./scripts/siocomm.sh < train800x600xrgb32-1280B.raw
    
- USB bitfile
  
  Connect the second USB interface labeled **US2**. A USB device with
  **vendorID=1234** and **productID=abcd** should be listed if the host
  recognized it. Now, the image can be uploaded following the next command. It
  is recommended to unplug the **US1** USB interface after **US2** was plugged

  - 12F 800x600 USB 
  
    .. code-block::

      USBDEV="1234:abcd.01" ./scripts/siocomm.sh < train800x600xrgb24-1280B.raw
  
The following image should be displayed progressively on the monitor : 
  
[[/img/app_graphics/train.jpg|alt=train.jpg]]
  
Format and upload your own image
--------------------------------
  
- Download and install Imagemagick_
    
  Imagemagick_ is required by the scripts to convert *your_image.your_format* to a WIDTHxHEIGHT RGB888.
    
- Set the working directory to *./apps* and run according the downloaded bitfile
    
- For 800x600 **32bpp**
    
  .. code-block::
  
    make
    BSIZE=1280 WIDTH=800 PIXEL=**rgb32** ./scripts/img2siofmt.sh < *your_image.fmt* > myimage.raw
    ./scripts/siocomm.sh < myimage.raw
        
- For 800x600 **24bpp**
    
  .. code-block::
 
    make
    BSIZE=1280 WIDTH=800 PIXEL=**rgb24** ./scripts/img2siofmt.sh < *your_image.fmt* > myimage.raw
    ./scripts/siocomm.sh < myimage.raw
     
Other command's documentation
-----------------------------

- scripts/img2siofmt.sh

  It uses Imagemagick_ to convert an image to raw data format that is required
  by the application. WIDTH, PIXEL, WSIZE and BSIZE are parameters that can be
  set. Their default values match to ULX3S_. Image is read from standard input
  and processed data is written to standard output.
  
  - **WIDTH** : Image width size. Default value 800
  - **PIXEL** : Pixel format. values : [ rgb565, rgb32, rgb24 ]. Default value rgb565
  - **WSIZE** : Memory transfer word size. Default value 16 bits
  - **BSIZE** : Block transfer size. Default value 1280 Bytes

  Example :

  .. code-block::

      ./scripts/img2siofmt.sh < *your_image.ext* > *your_data.raw*

- scripts/siocomm.sh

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

Programming the bitfile
-----------------------

Follow the instruction on https://github.com/emard/ulx3s-bin to upload bitfiles
into the kit. A binary version of *ujprog* for Windows can be found at
https://github.com/emard/ulx3s-bin/tree/master/usb-jtag/win64mingw.
Once the kit is connected to the computer through the USB interface labeled US1,
you can proceed with the bitfile upload

- 12F  800x600 UART 3MBd

  .. code-block::

        ujprog LFE5U12F6C-SDRAM133MHz-UART3MBd-HDMI800x600x32bpp.bit

- 12F 800x600 USB 

  .. code-block::

        ujprog LFE5U12F8C-SDRAM225MHz-USBFS-HDMI800x600x24bpp.bit

Prepare the software
--------------------

- The `mingw-w64 <https://www.mingw-w64.org/>`_ development kit is required to
  compile the tools. Download and install a POSIX binary 
  https://github.com/niXman/mingw-builds-binaries/releases

- Download the repository code

  - Download the repository code at https://github.com/hdl4fpga/hdl4fpga.git
  - Change to the *<hdl4fpga repository>/apps* open a **CMD** windows 

- Install `libusb <https://libusb.info/>`_ 

  - Download `libusb <https://libusb.info/>`_  windows binaries
  - Extract the content and change to <libusb binary>/libusb-MinGW-x64 folder
  - Copy *include* and *lib* to *<hdl4fpga repository>/apps* folder

- Install libusb drivers

  - Download the Zadig USB driver installation from https://zadig.akeo.ie
  - Select device according to next image
  - Check the numbers are the same that those in the blue circle
  - Select the driver that is in the red circle
  - Press install driver

[[/img/zadig.png|alt=zadig.png]]

- Make programs

  .. code-block::
  
    mingw32-make


**It is important to open a CMD command line as it is essential to use standard input/output redirect and command pipes**

Upload the image
----------------
  
- UART bitfile

  Set *host, speed and tty* values to upload the image. If the default values are
  already suitable for your setup, there's no need to change them. Use the
  *export* command to set those that are needed. An example to change the serial
  port value would be:

  .. code-block::
  
    set tty=COM3
    

  - **host**   : Default value is *unset*. UART is used instead If it is unset. Hostname of the kit if Ethernet capable device is available.
  - **tty**    : Default value */dev/ttyUSB0*. Serial port device.
  - **speed**  : Default value *3MBds*. Serial port speed.
  - **usbdev** : Default value is *unset*. USB device


- 12F 800x600 UART 3MBd
  
  .. code-block::
  
    ./scripts/siocomm.bat < train800x600xrgb32-1280B.raw
  

- USB bitfile
  
  Connect the second USB interface labeled **US2**. A USB device with
  **vendorID=1234** and **productID=abcd** should be listed if the host
  recognized it. Now, the image can be uploaded following the next command. It
  is recommended to unplug the **US1** USB interface after **US2** was plugged
    
  - 12F 800x600 USB 
    
  .. code-block::
    
    set usbdev=1234:abcd.01 & ./scripts/siocomm.bat < train800x600xrgb24-1280B.raw
    
The following image should be displayed progressively on the monitor : 
  
[[/img/app_graphics/train.jpg|alt=train.jpg]]
  
Format and upload your own image
--------------------------------
  
- Download and install Imagemagick_
    
  Imagemagick_ is required by the scripts to convert *your_image.your_format* to a WIDTHxHEIGHT RGB888.
    
- Set the working folder to *./apps* and run according the downloaded bitfile
    
- For 800x600 **32bpp**
    
  .. code-block::
    
      make
      set bsize=1280 & set width=800 & set pixel=**rgb32** ./scripts/img2siofmt.bat < *your_image.fmt* > myimage.raw
      ./scripts/siocomm.bat < myimage.raw
        
- For 800x600 **24bpp**
    
  .. code-block::
    
    make
    set bsize=1280 & set width=800 & set pixel=**rgb24** ./scripts/img2siofmt.sh < *your_image.fmt* > myimage.raw
    ./scripts/siocomm.bat < myimage.raw
     
Other command's documentation
-----------------------------

- scripts/img2siofmt.bat

  It uses Imagemagick_ to convert an image to raw data format that is required
  by the application. *width*, *pixel*, *wsize* and *bsize* are parameters that can be
  set. Their default values match to ULX3S_. Image is read from standard input
  and processed data is written to standard output

  - **width** : Image width size. Default value 800
  - **pixel** : Pixel format. values : [ rgb565, rgb32, rgb24 ]. Default value rgb565
  - **wsize** : Memory transfer word size. Default value 16 bits
  - **bsize** : Block transfer size. Default value 1280 Bytes .

  Example :

  .. code-block::

    ./scripts/img2siofmt.bat < *your_image.ext* > *your_data.raw*

- scripts/siocomm.bat

  Send formatted data to the kit. *HOST*, *SPEED* and *TTY* can be set as desired.
  Their default match for serial port. Data is read from standard input and sent
  to the communication port.

  - **host**  : kit's hostname, if an internet capable interface is available. if it is unset, serial port will be used instead. default value is *unset*.
  - **tty**   : serial port device. default value *COM3*.
  - **speed** : Serial port speed. Default value *3MBds*.

  Example :

  .. code-block::

    ./scripts/siocomm.bat < *your_data.raw*