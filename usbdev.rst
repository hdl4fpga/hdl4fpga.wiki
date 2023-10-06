Standalone Full Speed USB device 
================================

Features
--------
- Standalone device
- Full Speed
- Base clock frequency : 36 MHz
- Serial data
- 512 bits Receive FIFO
- 512 bits Transmit FIFO

Functionality
-------------

It provides a communication link to a Host USB. `Libusb <https://libusb.info/>`_
can be used to transfer data to or from the host PC.

[[/svg/usbdev.svg]]

.. image:: ./svg/usbdev.svg
   :height: 100px
   :width: 200px
   :alt: Alternative text

Generics
--------

+----------------------+----------------------+-----------------------+
| **Name**             | **Description**      | **Comments**          |
+----------------------+----------------------+-----------------------+
|| **device_dscptr**   || device descriptor   || idVendor 0x1234      |
||                     ||                     || idProduct 0xabcd     |
+----------------------+----------------------+-----------------------+
| **config_dscptr**    | config descriptor    |                       |
+----------------------+----------------------+-----------------------+
| **string_dscptr**    | string descriptor    |                       |
+----------------------+----------------------+-----------------------+
| **interface_dscptr** | interface descriptor |                       |
+----------------------+----------------------+-----------------------+
|| **endpoint_dscptr** || endpoint descriptor || Input endpoint 0x01  |
||                     ||                     || Output endpoint 0x01 |
+----------------------+----------------------+-----------------------+

Ports
-----

+--------------+----------+----------------------+--------------+
| **Name**     | **Mode** | **Description**      | **Comments** |
+--------------+----------+----------------------+--------------+
| **clk**      | input    | Base clock           | 36 \ MHz     |
+--------------+----------+----------------------+--------------+
| **cken**     | output   | sample signal        |              |
+--------------+----------+----------------------+--------------+
| **rxdv**     | output   | receive data valid   |              |
+--------------+----------+----------------------+--------------+
| **rxbs**     | input    | receive data busy    |              |
+--------------+----------+----------------------+--------------+
| **rxd**      | output   | receive data         | 1 bit        |
+--------------+----------+----------------------+--------------+
| **txen**     | input    | transmit data enable |              |
+--------------+----------+----------------------+--------------+
| **txbs**     | output   | transmit data busy   |              |
+--------------+----------+----------------------+--------------+
| **txd**      | input    | transmit data        | 1 bit        |
+--------------+----------+----------------------+--------------+
| **dev_cfgd** | output   | device configured    |              |
+--------------+----------+----------------------+--------------+
| **dev_addr** | output   | device address       |              |
+--------------+----------+----------------------+--------------+
| **dev_endp** | output   | device endpoint      |              |
+--------------+----------+----------------------+--------------+