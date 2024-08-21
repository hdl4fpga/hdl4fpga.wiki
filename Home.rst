.. _ULX3S: http://radiona.org/ulx3s

ScopeIO
=======

ScopeIO is a tool to display the waveforms of signals. These signals can be from
inside the FPGA itself or can be external. In its simplest form, it is an
oscilloscope.  The control can be standalone, using four buttons, or it can be
remote, using LAN, USB, or a UART port. Widgets are highlighted when they are
focused and blink when they can be modified


.. image:: ./img/app_scopeio/screenshot.jpeg

Reading readings
----------------

.. figure:: ./svg/readings.svg

Navigation
----------

There are two hierarchy levels: level 0 and level 1. When pressing NEXT or
PREVIOUS, the focus jumps while keeping the focused widget on the corresponding
level. By pressing ENTER, you move to a lower level, and by pressing EXIT, the
focus goes up a level. When the lowest level is reached, pressing ENTER will
cause the focused widget to start blinking. The new state is MODIFY, and by
pressing INCREASE or DECREASE, the corresponding field can be changed. Pressing
EXIT or ENTER will exit the MODIFY state and return to NAVIGATE
The navigation sequence always remains on the same hierarchy level
The navigation sequence always keeps itself on the same hierarchy leve.

Navigation keys
---------------

+--------+----------+----------------+
| Button | Navigate | Modify         |
+========+==========+================+
| LEFT   | Exit     | Exit           |
+--------+----------+----------------+
| UP     | Previous | Increase value |
+--------+----------+----------------+
| DOWN   | Next     | Decrease value |
+--------+----------+----------------+
| RIGHT  | Enter    | Exit           |
+--------+----------+----------------+

Sequence at level 0
-------------------

.. figure:: ./svg/sequence0.svg

Sequence at level 1
-------------------

.. figure:: ./svg/sequence1.svg
   :align: left

Kits
====

ULX3S_
------

+-------------------------------------------------------+
| Analag inputs                                         |
+======+======+======+======+======+======+======+======+
| GN14 | GP14 | GN15 | GP15 | GN16 | GP16 | GN17 | GP17 |
+------+------+------+------+------+------+------+------+

Output self-generated signals to test points

+-------------------------------------------------------+
| Digital outputs                                       |
+======+======+======+======+======+======+======+======+
| GN27 | GP27 | GN26 | GP26 | GN25 | GP25 | GN24 | GP24 |
+------+------+------+------+------+------+------+------+

.. image:: ./img/app_scopeio/scopeio-ulx3s.png
