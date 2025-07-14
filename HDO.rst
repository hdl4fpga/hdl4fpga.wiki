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
