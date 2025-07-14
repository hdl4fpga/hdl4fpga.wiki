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
'hello world.' Apologies are offered if your translation isn't included, but
it's easy to add your own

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

    testbench.vhd:20:17:@0ms:(report note): hello world

To change the language, for example to Spanish, simply change the code en to es
in the line.

.. code-block:: vhdl

    report helloworld**".en='language not set'";

the new line will be :


.. code-block:: vhdl

    report helloworld**".es='language not set'";


After compiling and running the with new modification, the output will be :

.. code-block:: text

    testbench.vhd:20:17:@0ms:(report note): hola mundo

If the language code isn't set, a default value of 'language not set' will be
printed instead. This message is configured after the equals sign (=).

***********************
A synchronous DRAM case 
***********************

.. code-block:: javascript

    const sdram_addr = { ba :2, row :13, col : 9 };
    const ba = sdram_addr.ba;

To demonstrate how HDO works in a hardware context, a parameter for a
Synchronous DRAM address bus will be defined. This bus would be composed of two
bank address lines, thirteen row address lines, and nine column address lines. 
For each of these, a corresponding element will be defined, and their respective
tags will be ba, row, and col. Each element is composed of its tag followed by a
colon (:) and its content. Individual elements are separated by a comma (,), and
the entire structure will be enclosed within matching brackets ({}).
The resulting format will be: {ba : 2, row : 13, col : 9}. This value will be
used for the initialization of the string constant sdram_addr, as shown on the
following line.

  
.. code-block:: vhdl

    constant sdram_addr : string := "{ba : 2, row : 13, col : 9}";

To access the content of each element, the double star operator (**) is applied
to sdram_addr as the first operand, followed by a dot (.) and the tag of the
element whose content is sought. The double star operator (**) is defined in the
hdo package. The constant ba will be initialized with the value 2 by the
following sentence:

.. code-block:: vhdl

    constant ba : string := sdram_addr**".ba";

After compiling the HDO package along with the following snippet and running the
testbench

.. code-block:: vhdl
    :caption: testbench.vhd

    use work.hdo.all;

    entity testbench is
    end;

    architecture hdo_tb of testbench is
        constant sdram_addr : string := "{ba : 2, row : 13, col : 9}";
    begin
        process
            constant ba : string := sdram_addr**".ba";
        begin
            report "bank address " & ba;
            wait;
        end process;
    end;

The output will be : 

.. code-block:: text

    @0ms:(report note): bank address 2

*******************************
Defining VHDL array constraints 
*******************************

.. code-block:: javascript

    const sdram_addr = { ba :2, row :13, col : 9 };

    var ba=[];  ba.length  = sdram_addr.ba;
    var row=[]; row.length = sdram_addr.row;
    var col=[]; col.length = sdram_addr.col;

The HDO package defines the double star operator (**) to return an integer
value, which can then be used to define array constraints. The following code
defines three vectors, each corresponding to one of the elements in the address
organization.

.. code-block:: vhdl

    signal  ba  : std_logic_vector(0 to  sdram_addr**".ba"-1);
    signal  row : std_logic_vector(0 to  sdram_addr**".row"-1);
    signal  col : std_logic_vector(0 to  sdram_addr**".col"-1);

A complete testbench is provided below.

.. code-block:: vhdl
    :caption: testbench.vhd

    use work.hdo.all;

    library ieee;
    use ieee.std_logic_1164.all;

    entity testbench is
    end;

    architecture hdo_tb of testbench is
        constant sdram_addr : string := "{ba : 2, row : 13, col : 9}";

        signal  ba  : std_logic_vector(0 to  sdram_addr**".ba"-1);
        signal  row : std_logic_vector(0 to  sdram_addr**".row"-1);
        signal  col : std_logic_vector(0 to  sdram_addr**".col"-1);
    begin
        process
        begin
            report "bank   right : " & natural'image(ba'right);
            report "row    right : " & natural'image(row'right);
            report "column right : " & natural'image(col'right);
            wait;
        end process;
    end;

Compiling and running with GHDL gives the following output:

.. code-block:: text

    @0ms:(report note): bank   right : 1
    @0ms:(report note): row    right : 12
    @0ms:(report note): column right : 8

**************
Nested objects
**************

.. code-block:: javascript

    const sdram_orgz = {
        addr : { ba : 2, row : 13, col :  9},
        data : { dm : 2, dq : 16}};
    const sdram_addr = sdram_orgz.addr;

    var ba=[];  ba.length  = sdram_addr.ba;
    var row=[]; row.length = sdram_addr.row;
    var col=[]; col.length = sdram_addr.col;
    var dq=[];  dq.length  = sdram_orgz.data.dq;
    var dm=[];  dm.length  = sdram_orgz.data.dm;

A new sdram_orgz object is added by the following code. This object defines a
data organization for dq and dm, having values of 16 and 2, respectively. The
hierarchy for both address and data organization values is preserved by nesting
the addr and data objects within sdram_orgz.

.. code-block:: vhdl

    constant sdram_orgz : string := "{"         &
        "addr : { ba : 2, row : 13, col :  9}," &
        "data : { dm : 2, dq : 16}}";

To retrieve the address organization object, the sdram_orgz**” .addr” expression
is used. The following code demonstrates how this object is obtained and used to
initialize sdram_addr.


.. code-block:: vhdl

    constant sdram_addr : string := sdram_orgz**".addr";

The signal arrays dq and dm can be constrained by directly accessing sdram_orgz
using .data.dq and .data.dm, respectively


.. code-block:: vhdl

    signal dq : std_logic_vector(0 to sdram_orgz**".data.dq"-1);
    signal dm : std_logic_vector(0 to sdram_orgz**".data.dm"-1);


.. code-block:: vhdl
    :caption: testbench.vhd

    use work.hdo.all;

    library ieee;
    use ieee.std_logic_1164.all;

    entity testbench is
    end;

    architecture hdo_tb of testbench is
        constant sdram_orgz : string := "{"         &
            "addr : { ba : 2, row : 13, col :  9}," &
            "data : { dm : 2, dq : 16}}";
        constant sdram_addr : string := sdram_orgz**".addr";

        signal ba  : std_logic_vector(0 to  sdram_addr**".ba"-1);
        signal row : std_logic_vector(0 to  sdram_addr**".row"-1);
        signal col : std_logic_vector(0 to  sdram_addr**".col"-1);

        signal dq  : std_logic_vector(0 to sdram_orgz**".data.dq"-1);
        signal dm  : std_logic_vector(0 to sdram_orgz**".data.dm"-1);
    begin
        process
        begin
            report "sdram_addr   : " & sdram_addr;
            report "bank   right : " & natural'image(ba'right);
            report "row    right : " & natural'image(row'right);
            report "column right : " & natural'image(col'right);
            report "dq     right : " & natural'image(col'right);
            report "dm     right : " & natural'image(col'right);
            wait;
        end process;
    end;

Running the code, it got.

.. code-block:: text

    @0ms:(report note): sdram_addr   : { ba : 2, row : 13, col :  9}
    @0ms:(report note): bank   right : 1
    @0ms:(report note): row    right : 12
    @0ms:(report note): column right : 8
    @0ms:(report note): dq     right : 15
    @0ms:(report note): dm     right : 1

****************************************
String values and floating point numbers
****************************************

There are different generations of Synchronous DRAM (SDRAM). To describe these
variations, a generation element is added. This element, identified by the tag
generation, is populated with the value sdr to indicate that it is a single data
rate generation.

.. code-block:: vhdl

    "generation : sdr,"

Strings can be escaped by enclosing them within single quotes (') or double
quotes ("). Characters can be escaped using a backslash (\)
Timing parameters are also added to the new object sdram_chip so that the
required number of cycles to control the device can be calculated. As the cycles
depend on the desired operating frequency, their values are represented as
floating-point real numbers. The double star operator (**) is also defined in
the hdo package to return the corresponding real number.

   
.. code-block:: vhdl

    constant sdram_chip : string := "{" &
        "generation : sdr,"             &
        "orgz : {"                      &
            "addr:{"                    &
                "ba  :  2,"             &
                "row : 13,"             &
                "col :  9},"            &
            "data:{"                    &
                "dm :  2,"              &
                "dq : 16}},"            &
        "tmng : {"                      &
            "tWR   : 25.0e-9,"          &
            "tRCD  : 15.0e-9,"          &
            "tRP   : 15.00e-9,"         &
            "tMRD  : 15.0e-9,"          &
            "tRFC  : 66.0e-9,"          &
            "tREFI : 7.8125e-6}}";

The testbench for sdram_chip is provided below.

.. code-block:: vhdl
    :caption: testbench.vhd

    use work.hdo.all;

    library ieee;
    use ieee.std_logic_1164.all;

    entity testbench is
    end;

    architecture hdo_tb of testbench is
        constant sdram_chip : string := "{" &
            "generation : sdr,"             &
            "orgz : {"                      &
                "addr:{"                    &
                    "ba  :  2,"             &
                    "row : 13,"             &
                    "col :  9},"            &
                "data:{"                    &
                    "dm :  2,"              &
                    "dq : 16}},"            &
            "tmng : {"                      &
                "tWR   : 25.0e-9,"          &
                "tRCD  : 15.0e-9,"          &
                "tRP   : 15.00e-9,"         &
                "tMRD  : 15.0e-9,"          &
                "tRFC  : 66.0e-9,"          &
                "tREFI : 7.8125e-6}}";
        constant sdram_addr : string := sdram_chip**".orgz.addr";

        signal ba  : std_logic_vector(0 to  sdram_addr**".ba"-1);
        signal row : std_logic_vector(0 to  sdram_addr**".row"-1);
        signal col : std_logic_vector(0 to  sdram_addr**".col"-1);

        signal dq  : std_logic_vector(0 to sdram_chip**".orgz.data.dq"-1);
        signal dm  : std_logic_vector(0 to sdram_chip**".orgz.data.dm"-1);
    begin
       process
       begin
           report "sdram_addr   : " & sdram_addr;
           report "generation   : " & string'(sdram_chip**".generation");
           report "bank   right : " & natural'image(ba'right);
           report "row    right : " & natural'image(row'right);
           report "column right : " & natural'image(col'right);
           report "dq     right : " & natural'image(dq'right);
           report "dm     right : " & natural'image(dm'right);
           report "tWR          : " & real'image(sdram_chip**".tmng.tWR");
           wait;
       end process;
    end;

Output of the code:

.. code-block:: text

    @0ms:(report note): sdram_addr   : {ba  :  2,row : 13,col :  9}
    @0ms:(report note): generation   : sdr
    @0ms:(report note): bank   right : 1
    @0ms:(report note): row    right : 12
    @0ms:(report note): column right : 8
    @0ms:(report note): dq     right : 15
    @0ms:(report note): dm     right : 1
    @0ms:(report note): tWR          : 2.5000000000000002e-8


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
