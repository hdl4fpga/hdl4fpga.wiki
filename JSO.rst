.. contents:: 
   :depth: 2

Description
-----------

`JSO <httpsyy://github.com/hdl4fpga/hdl4fpga/tree/snapshot/library/basic/jso.vhd>`_ is
a standalone VHDL package that facilitates the extraction of substring values.
The string syntax is similar to JavaScript object. 

Testing
-------

- Example:

    .. code-block:: vhdl

       process 
       begin
              report "VALUE -> " & resolve("[ 0, [ tag2 : abcde, tag3 : 12345 ]] [1]['tag3']");
              wait;
       end process;
       
- Compile

    .. code-block::

       ghdl -a hdl4fpga/library/jso.vhd 
       ghdl -a hdl4fpga/library/testbench.vhd
       ghdl -a hdl4fpga/library/jso_tb.vhd
       ghdl -r testbench

- Return value

    .. code-block::

       VALUE -> 12345

Try yours
---------

       Edit `jso_tb.vhd <https://github.com/hdl4fpga/hdl4fpga/tree/snapshot/library/testbench/jso_tb.vhd>`_
       and recompile

JSO string syntax
-----------------

    .. code-block::

       object : [ tag ':' ] value { key } ;

       key    : { key } key
              | '.' tag
              | '[' tag ']'
              | '{' tag '}'
              ;

       value  : string
              | list
              ;
       
       list   : '[' { object ',' } object ']';
              | '{' { object ',' } object '}'
              ;
       
       tag    : string ;