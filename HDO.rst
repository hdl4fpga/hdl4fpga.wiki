.. contents:: 
   :depth: 2

##########################################################################
Hardware Description Object: A VHDL Package for JSON-like Parameter Access
##########################################################################

This standalone VHDL package provides a convenient way to access parameters
using a JSON-like syntax. It's designed for broad compatibility, supporting
VHDL-1987 and all subsequent versions.It was tested with various synthesis
tools from different FPGA manufacturers, including Xilinx (ISE 14.7, Vivado),
Intel Altera (Quartus Web), and Lattice Semiconductor (Diamond). It also
functions with the open-source tool GHDL.

*******************
Getting HDO package
*******************

The HDO package can be obtained from the following link:

* `HDO Package on GitHub <https://github.com/hdl4fpga/hdl4fpga/blob/snapshot/library/basic/hdo.vhd>`_

***********
Hello World
***********

The object helloworld contains several well-known translations of the phrase
"hello world." I apologize if your translation is not included, but it is easy
to add your own

.. code-block:: vhdl
    :caption: testbench.vhd

    use work.hdo.all;
    library ieee;
    use ieee.std_logic_1164.all;


    entity testbench is
    end;

    architecture hdo_tb of testbench is
        constant helloworld : string := "{" &
            "en : hello world,"             &
            "es : hola mundo,"              &
            "fr : Bonjour le monde,"        &
            "gr : Hallo Welt,"              &
            "hr : zdravo svijete,"          &
            "it : Ciao mondo,"              &
            "pt : olá mundo}";
    begin
        process
        begin
            report helloworld**".en='language not set'";
            wait;
        end process;
    end;

Once the HDO package is downloaded and the snippet saved as testbench.vhd, they
can be compiled and run using GHDL with the following command:

.. code-block:: bash
    
    ghdl -c hdoo.vhd testbench.vhd -r testbench

The output will be:


.. code-block:: text

    testbench.vhd:21:17:@0ms:(report note): hello world

HDO string syntax
-----------------

.. code-block::

   hdo : [ tag ':' ] value  key 
       : hdo { '=' hdo }
       ;

   key    : '.' tag
          | '[' tag ']'
          | '{' tag '}'
          ;

   value  : string
          | list
          ;
   
   list   : '[' { value ',' } value ']';
          | '{' { value ',' } value '}'
		  : value
          ;
   
   tag    : string ;
