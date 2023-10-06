Standalone Full Speed USB device 
================================

Features
--------
- Standalone device
- Full Speed
- Base clock frequency : 36 MHz
- Serial data
- 512 bits Received FIFO
- 512 bits Transmit FIFO

Functionality
-------------

It provides a communication link to a Host USB. 

[[/svg/usbdev.svg]]

Ports
-----

+----------+----------------------+--------+--------+
| **clk**  | Base clock           | input  | 36 MHz |
+----------+----------------------+--------+--------+
| cken     | sample signal        | output |        |
+----------+----------------------+--------+--------+
| rxdv     | receive data valid   | output |        |
+----------+----------------------+--------+--------+
| rxbs     | receive data busy    | input  |        |
+----------+----------------------+--------+--------+
| rxd      | receive data         | output | 1 bit  |
+----------+----------------------+--------+--------+
| txen     | transmit data enable | input  |        |
+----------+----------------------+--------+--------+
| txbs     | transmit data busy   | output |        |
+----------+----------------------+--------+--------+
| txd      | transmit data        | input  | 1 bit  |
+----------+----------------------+--------+--------+
| dev_cfgd | device configured    | output |        |
+----------+----------------------+--------+--------+
| dev_addr | device address       | output |        |
+----------+----------------------+--------+--------+
| dev_endp | device endpoint      | output |        |
+----------+----------------------+--------+--------+