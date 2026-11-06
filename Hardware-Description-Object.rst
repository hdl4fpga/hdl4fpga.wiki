.. contents:: 
   :depth: 3

##########################################################################
Hardware Description Object: A VHDL Package for JSON-like Parameter Access
##########################################################################

This standalone VHDL package provides a convenient way to access parameters
using a JSON-like syntax. This document describes the maintained
``library/basic/hdo-codex.vhd`` implementation. It is directly validated with
VHDL-93 and later; VHDL-87 use requires the project's preprocessing flow for
the compatibility-marked diagnostics and attributes. The package has also
been used with FPGA synthesis tools and with the open-source tool GHDL.

*******************
Getting HDO package
*******************

The HDO package can be obtained from the following link:

* `HDO-Codex package on GitHub <https://github.com/hdl4fpga/hdl4fpga/blob/snapshot/library/basic/hdo-codex.vhd>`_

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
    
    ghdl -a --std=93 library/basic/hdo-codex.vhd testbench.vhd
    ghdl -e --std=93 testbench
    ghdl -r --std=93 testbench

This will produce the output:

.. code-block:: text

    testbench.vhd:21:9:@0ms:(report note): hello world

To change the language, for example to Spanish, simply change the code en to es
in the line.

.. code-block:: vhdl

    report helloworld**".en='language not set'";

the new line will be :


.. code-block:: vhdl

    report helloworld**".es='language not set'";

After recompilation and execution, the output will be:

.. code-block:: text

    testbench.vhd:21:9:@0ms:(report note): hola mundo

If the language code isn't set, a default value of 'language not set' will be
printed instead. This message is configured after the equals sign (=).

***********************
A synchronous DRAM case 
***********************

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

A testbench illustrating this is:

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

Compiling and running this testbench will yield:

.. code-block:: text

    testbench.vhd:12:9:@0ms:(report note): bank address 2

*******************************
Defining VHDL array constraints 
*******************************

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

Compiling and running this with GHDL will produce:

.. code-block:: text

    testbench.vhd:18:9:@0ms:(report note): bank   right : 1
    testbench.vhd:19:9:@0ms:(report note): row    right : 12
    testbench.vhd:20:9:@0ms:(report note): column right : 8


**************
Nested objects
**************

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

A comprehensive testbench for nested objects:

.. code-block:: vhdl
    :caption: testbench.vhd

    use work.hdo.all;

    library ieee;
    use ieee.std_logic_1164.all;

    entity testbench is
    end;

    architecture hdo_tb of testbench is
        constant sdram_orgz : string := "{"        &
            "addr : { ba : 2, row : 13, col : 9}," &
            "data : { dm : 2, dq  : 16}}";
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
            report "dq     right : " & natural'image(dq'right);
            report "dm     right : " & natural'image(dm'right);
            wait;
        end process;
    end;

Running this code produces:

.. code-block:: text

    testbench.vhd:24:9:@0ms:(report note): sdram_addr   : { ba : 2, row : 13, col : 9}
    testbench.vhd:25:9:@0ms:(report note): bank   right : 1
    testbench.vhd:26:9:@0ms:(report note): row    right : 12
    testbench.vhd:27:9:@0ms:(report note): column right : 8
    testbench.vhd:28:9:@0ms:(report note): dq     right : 15
    testbench.vhd:29:9:@0ms:(report note): dm     right : 1

****************************
Arrays, indexes, and aliases
****************************

Both square brackets and braces can be used for positional path indexes. The
following forms are equivalent:

.. code-block:: vhdl

    object**".items[1]"
    object**".items{1}"

For example:

.. code-block:: vhdl

    constant object : string := "{items:[value:1,2]}";

    -- positional access
    object**".items[0]"      -- "1"
    object**".items{1}"      -- "2"

When an element has a tag, the tag can also be used as a path component:

.. code-block:: vhdl

    constant object : string := "{items:[1,value:2]}";
    object**".items.value"   -- "2"

Key lookup scans the whole collection, so unkeyed elements before a keyed
element do not prevent a later match. Accessing a child of a scalar remains an
empty result; for example ``.items[0].value`` is empty in the last example.

The parser treats ``{}`` and ``[]`` as matching delimiters when walking a
collection. Mismatched closing delimiters are reported as parser failures.

************************
Typed operator overloads
************************

The ``**`` operator is overloaded. The expected VHDL result type selects the
conversion:

.. code-block:: vhdl

    constant text  : string  := string'(object**".name");
    constant count : integer := object**".count";
    constant ratio : real    := object**".ratio";
    constant flag  : boolean := object**".enabled";

Use a qualified expression such as ``string'(...)`` when the context does not
otherwise determine the desired overload.

Missing string paths return an empty string. Missing numeric paths use the
numeric default behavior (integer zero and real zero); missing logic-vector
paths return ``"X"``. A path may include a default after ``=`` when a caller
wants an explicit fallback value.

************************
Escaping and validation
************************

String values may be enclosed in single or double quotes. A backslash escapes
the following character, including a quote or another backslash. Numeric
conversion accepts decimal, binary, and hexadecimal forms supported by the
package. Invalid real-number characters are reported as failures rather than
silently converted.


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
quotes ("). Characters can be escaped using a backslash (\\)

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

The output of this code is:

.. code-block:: text

    testbench.vhd:38:8:@0ms:(report note): sdram_addr   : {ba  :  2,row : 13,col :  9}
    testbench.vhd:39:8:@0ms:(report note): generation   : sdr
    testbench.vhd:40:8:@0ms:(report note): bank   right : 1
    testbench.vhd:41:8:@0ms:(report note): row    right : 12
    testbench.vhd:42:8:@0ms:(report note): column right : 8
    testbench.vhd:43:8:@0ms:(report note): dq     right : 15
    testbench.vhd:44:8:@0ms:(report note): dm     right : 1
    testbench.vhd:45:8:@0ms:(report note): tWR          : 2.5000000000000002e-8


*****************
Working as object
*****************

The next step is to add an SDRAM chip database. Within this database, each
object represents a chip, with all its corresponding parameters nested inside.

As new SDRAM generations appear, new timing parameters are introduced. Some of
these parameters depend solely on the generation, while others are dependent on
both the generation and the specific chip. The next code shows this new object
named sdram_db. There the tag for each nested object represents a the chip
manufacturer part number ID


.. code-block:: vhdl

    constant sdram_db : string := "{" &
        "MT48LC16M16MA2-7E : {generation : sdr,  orgz : {addr : { ba : 2, row : 13, col : 9}, data : { dm : 2, dq : 16}}, tmng : {tWR : 25.0e-9, tRCD  : 15.0e-9, tRP : 15.00e-9, tMRD : 15.0e-9,  tRFC :  66.0e-9,  tREFI : 7.8125e-6}}," &
        "MT46V16M16M-6T    : {generation : ddr,  orgz : {addr : { ba : 2, row : 13, col : 9}, data : { dm : 2, dq : 16}}, tmng : {tWR : 15.0e-9, tRCD : 15.0e-9,  tRP : 15.00e-9, tMRD : 12.0e-9,  tRFC :  72.0e-9,  tREFI : 7.8125e-6}}}";

The generation_db object serves as a database where all generation-dependent
parameters are defined. It can be observed that the cl objects of the two
generations have different tags, which indicate which values are valid for each
generation


.. code-block:: vhdl

    constant generation_db : string := "{"                               &
        "sdr : {"                                                        &
            "bl   : { '000' : 0, '001' : 1, '010' : 2, '011' : 4 },"     &
            "cl   : { '001' : 1, '010' : 2, '011' : 3 },"                &
            "tmng : { tPreRST : 100.0e-6, cDLL : 200, tCAS : 15.0e-9}}," &
        "ddr : {"                                                        &
            "bl   : { '001' : 2, '010' : 4, '011' : 8},"                 &
            "cl   : { '010' : 4, '110' : 5, '011' : 6},"                 &
            "cwl  : { '000' : 2},"                                       &
            "tmng : { tPreRST : 200.0e-6, cDLL : 200, tCAS : 15.0e-9}}}";

Chip parameters are obtained using the double star operator, with the part
number ID serving as the parameter

.. code-block:: vhdl

    constant sdram_chip : string := sdram_db**".MT48LC16M16MA2-7E";

The next line accesses the generation element value of sdram_chip. This value is
then used directly to retrieve the latency value corresponding to the cl
register within generation_db. The generation_db itself contains all SDRAM
parameters that depend solely on the generation.

.. code-block:: vhdl

    report "cas latency : " & string'((generation_db**('.'&string'(sdram_chip**".generation")))**".cl.'001'");

A full example for compilation and execution:

.. code-block:: vhdl
    :caption: testbench.vhd

    use work.hdo.all;

    library ieee;
    use ieee.std_logic_1164.all;

    entity testbench is
    end;

    architecture hdo_tb of testbench is
        constant sdram_db : string := "{" &
            "MT48LC16M16MA2-7E : {generation : sdr,  orgz : {addr : { ba : 2, row : 13, col : 9}, data : { dm : 2, dq : 16}}, tmng : {tWR : 25.0e-9, tRCD  : 15.0e-9, tRP : 15.00e-9, tMRD : 15.0e-9,  tRFC :  66.0e-9,  tREFI : 7.8125e-6}}," &
            "MT46V16M16M-6T    : {generation : ddr,  orgz : {addr : { ba : 2, row : 13, col : 9}, data : { dm : 2, dq : 16}}, tmng : {tWR : 15.0e-9, tRCD : 15.0e-9,  tRP : 15.00e-9, tMRD : 12.0e-9,  tRFC :  72.0e-9,  tREFI : 7.8125e-6}}}";
        constant generation_db : string := "{"                               &
            "sdr : {"                                                        &
                "bl   : { '000' : 0, '001' : 1, '010' : 2, '011' : 4 },"     &
                "cl   : { '001' : 1, '010' : 2, '011' : 3 },"                &
                "tmng : { tPreRST : 100.0e-6, cDLL : 200, tCAS : 15.0e-9}},"     &
            "ddr : {"                                                    &
                "bl   : { '001' : 2, '010' : 4, '011' : 8},"                 &
                "cl   : { '010' : 4, '110' : 5, '011' : 6},"                 &
                "cwl  : { '000' : 2},"                                       &
                "tmng : { tPreRST : 200.0e-6, cDLL : 200, tCAS : 15.0e-9}}}";
        constant sdram_chip : string := sdram_db**".MT48LC16M16MA2-7E";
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
            report "cas latency  : " & string'((generation_db**('.'&string'(sdram_chip**".generation")))**".cl.'001'");
            wait;
        end process;
    end;

Output:

.. code-block:: text

    testbench.vhd:35:9:@0ms:(report note): sdram_addr   : { ba : 2, row : 13, col : 9}
    testbench.vhd:36:9:@0ms:(report note): generation   : sdr
    testbench.vhd:37:9:@0ms:(report note): bank   right : 1
    testbench.vhd:38:9:@0ms:(report note): row    right : 12
    testbench.vhd:39:9:@0ms:(report note): column right : 8
    testbench.vhd:40:9:@0ms:(report note): dq     right : 15
    testbench.vhd:41:9:@0ms:(report note): dm     right : 1
    testbench.vhd:42:9:@0ms:(report note): tWR          : 2.5000000000000002e-8
    testbench.vhd:43:9:@0ms:(report note): cas latency  : 1

==========================================
Getting parameters for another part number
==========================================

When the part number ID is changed to 'MT46V16M16M-6T', the corresponding new
parameters are obtained.

.. code-block:: vhdl

    constant sdram_chip : string := sdram_db**".MT46V16M16M-6T";

This example is for MT46V16M16M-6T part number

.. code-block:: vhdl
    :caption: testbench.vhd

    use work.hdo.all;

    library ieee;
    use ieee.std_logic_1164.all;

    entity testbench is
    end;

    architecture hdo_tb of testbench is
        constant sdram_db : string := "{" &
            "MT48LC16M16MA2-7E : {generation : sdr,  orgz : {addr : { ba : 2, row : 13, col : 9}, data : { dm : 2, dq : 16}}, tmng : {tWR : 25.0e-9, tRCD  : 15.0e-9, tRP : 15.00e-9, tMRD : 15.0e-9,  tRFC :  66.0e-9,  tREFI : 7.8125e-6}}," & 
            "MT46V16M16M-6T    : {generation : ddr,  orgz : {addr : { ba : 2, row : 13, col : 9}, data : { dm : 2, dq : 16}}, tmng : {tWR : 15.0e-9, tRCD : 15.0e-9,  tRP : 15.00e-9, tMRD : 12.0e-9,  tRFC :  72.0e-9,  tREFI : 7.8125e-6}}}";
        constant sdram_chip : string := sdram_db**".MT46V16M16M-6T";
        constant generation_db : string := "{"                               &
            "sdr : {"                                                        &
                "bl   : { '000' : 0, '001' : 1, '010' : 2, '011' : 4 },"     &
                "cl   : { '001' : 1, '010' : 2, '011' : 3 },"                &
                "tmng : { tPreRST : 100.0e-6, cDLL : 200, tCAS : 15.0e-9}}," &
            "ddr : {"                                                        &
                "bl   : { '001' : 2, '010' : 4, '011' : 8},"                 &
                "cl   : { '010' : 4, '110' : 5, '011' : 6},"                 &
                "cwl  : { '000' : 2},"                                       &
                "tmng : { tPreRST : 200.0e-6, cDLL : 200, tCAS : 15.0e-9}}}";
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
            report "cas latency  : " & natural'image((generation_db**('.'&string'(sdram_chip**".generation")))**".cl.'010'");
            wait;
        end process;
    end;

Compiling and running will produce the following output: 

.. code-block:: text

    testbench.vhd:35:9:@0ms:(report note): sdram_addr   : { ba : 2, row : 13, col : 9}
    testbench.vhd:36:9:@0ms:(report note): generation   : ddr
    testbench.vhd:37:9:@0ms:(report note): bank   right : 1
    testbench.vhd:38:9:@0ms:(report note): row    right : 12
    testbench.vhd:39:9:@0ms:(report note): column right : 8
    testbench.vhd:40:9:@0ms:(report note): dq     right : 15
    testbench.vhd:41:9:@0ms:(report note): dm     right : 1
    testbench.vhd:42:9:@0ms:(report note): tWR          : 1.5000000000000002e-8
    testbench.vhd:43:9:@0ms:(report note): cas latency  : 4

**************
Default values
**************
It might be that the required tag is not set. If that is the case, a null string
is returned, but if a value is required, a default value can be set

None of the generations in generation_db possesses a valid cl '111' tag. If a
non-null value is required, it can be set to a default value. In this case, a
negative value is used to indicate an invalid state.

.. code-block:: vhdl

    report "cas latency : " & integer'image(((generation_db**('.'&string'(sdram_chip**".generation")))**".cl.'111'=-1"));

Default values can be anything, including objects. This proves very useful
because it eliminates the need to export parameters from lower to upper
components. If the user provides the object, the corresponding block will be
activated.

The following snippet initializes the waveform constant with 'none' in case the
object has not been set


.. code-block:: vhdl

    constant waveform : string  := layout**".waveform=none";

The following code checks the value of waveform and uses it to generate the
corresponding block. This eliminates the complexity of describing all parameters
at the highest hierarchy, yet it still allows the retrieval of parameters for
lower-level blocks, down to the very lowest

.. code-block:: vhdl
 
    waveform_g : if waveform /= "none" generate
        constant grid_height   : natural := waveform**".grid.height";
        constant grid_width    : natural := waveform**".grid.width";
        constant grid_unit     : natural := waveform**".grid.unit=32";
        constant min_storage   : natural := waveform**".min_storage=256";
        constant max_delay     : natural := waveform**".max_delay=16384";
        constant hzoffset_bits : natural := unsigned_num_bits(max_delay-1);
        constant vt            : string  := waveform**".vt";
        constant vt_unit       : real    := waveform**".axis.vertical.unit";

As mentioned before, a default value can be set in case the parameter hasn't
been set. Below there's an example of such a case.

.. code-block:: vhdl
 
    constant sdram_addr : string := sdram_orgz**".data={dq : 8, dm : 1}";

The next snippet constrains the range of ports based on the SDRAM generation.
sdram_data contains the chip parameters necessary to generate the SDRAM
controller. The length of the cl (CAS Latency) is determined by the generation.

While most generations have a cl length of 3, DDR3 uses a length of 4. By adding
a length object, which holds the cl register's length, within the DDR3
generation, the port range can be set to 4. If the length object isn't found, a
default value of 3 is used.

.. code-block:: vhdl
 
    port (
        ctlr_cl : in std_logic_vector(string'(generation_db**("."&string'(sdram_data**".generation=sdr")))**".length.cl=3"-1 downto 0) := (others => '0');
    
========================
Analyzing the expression
========================

.. code-block:: vhdl
    
    string'(generation_db**("."&string'(sdram_data**".generation=sdr")))**".length.cl=3"

First, sdram_data**".generation" retrieves the generation to which the chip
belongs. If the .generation element is not present, the default value sdr will be
returned.

With this returned generation, a lookup is performed on the generation_db
database to retrieve an object's length. That object contains the length of the
SDRAM CL register. If the length object is not defined, a default value of 3 is
returned.

The string' is a VHDL qualifier expression that some compilers require to
specify which overloaded function is being called.

In essence, this expression dynamically determines the CAS Latency (CL) register
length for an SDRAM chip based on its generation, with fallbacks to default
values if specific information is missing.

******
usbdev 
******

The following snippet corresponds to HDL4FPGA usbdev. This device acts as a
full-speed, non-CPU bridge, synchronously transferring data to and from a target
device. It leverages libusb for compatibility with UN*X and Windows operating
systems. For more information, you can visit
https://github.com/hdl4fpga/hdl4fpga/wiki/usbdev


.. code-block:: vhdl

    descriptor : string  := "{"                     &
        "device:{"                                  &
            "bLength             :0x12,"            &
            "bDescriptorType     :0x01,"            &
            "bcdUSB              :0x0110,"          &
            "bDeviceClass        :0x00,"            &
            "bDeviceSubClass     :0x00,"            &
            "bDeviceProtocol     :0x00,"            &
            "bMaxPacketSize0     :0x40,"            &
            "idVendor            :0x1234,"          &
            "idProduct           :0xabcd,"          &
            "bcdDevice           :0x0100,"          &
            "iManufacturer       :0x01,"            &
            "iProduct            :0x00,"            &
            "iSerialNumber       :0x00,"            &
            "bNumConfigurations  :0x01},"           &
        "configurations:[{"                         &
            "configuration:{"                       &
            "bLength             :0x09,"            &
            "bDescriptorType     :0x02,"            &
            "wTotalLength        :0x0020,"          &
            "bNumInterfaces      :0x01,"            &
            "bConfigurationValue :0x01,"            &
            "iConfiguration      :0x00,"            &
            "bmAttribute         :0xc0,"            &
            "MaxPower            :0x32},"           &
            "interfaces:[{"                         &
                "interface:{"                       &
                "bLength            :0x09,"         &
                "bDescriptorType    :0x04,"         &
                "bInterfaceNumber   :0x00,"         &
                "bAlternateSetting  :0x00,"         &
                "bNumEndpoints      :0x02,"         &
                "bInterfaceClass    :0x00,"         &
                "bInterfaceSubClass :0x00,"         &
                "bIntefaceProtocol  :0x00,"         &
                "iInterface         :0x00},"        &
                "endpoints:[{"                      &
                    "bLength          :0x07,"       &
                    "bDescriptorType  :0x05,"       &
                    "bEndpointAddress :0x01,"       &
                    "bmAttibutes      :0x02,"       &
                    "wMaxPacketSize   :0x0040,"     &
                    "bInterval        :0x00},"      &
                    "{"                             &
                    "bLength          :0x07,"       &
                    "bDescriptorType  :0x05,"       &
                    "bEndpointAddress :0x81,"       &
                    "bmAttibutes      :0x02,"       &
                    "wMaxPacketSize   :0x0040,"     &
                    "bInterval        :0x00}]}]}]," &
        "strings:["                                 &
            "string:{"                              &
                "bLength             :0x04,"        &
                "bDescriptorType     :0x03},"       &
            "wLANGID:["                             &
                "0x0409],"                          &
            "unicodes:[{"                           &
                "bLength            :0x12,"         &
                "bDescriptorType    :0x03,"         &
                "bString            :0x"            &
                to_string(to_utf16("HDL4FPGA"),16)&"}]]}";

************
Array access
************

The object is processed by a function to provide a memory map, including the
offset and length of each register. One interesting part of that object is the
following snippet

.. code-block:: vhdl

    "endpoints:[{"                      &
        "bLength          :0x07,"       &
        "bDescriptorType  :0x05,"       &
        "bEndpointAddress :0x01,"       &
        "bmAttibutes      :0x02,"       &
        "wMaxPacketSize   :0x0040,"     &
        "bInterval        :0x00},"      &
        "{"                             &
        "bLength          :0x07,"       &
        "bDescriptorType  :0x05,"       &
        "bEndpointAddress :0x81,"       &
        "bmAttibutes      :0x02,"       &
        "wMaxPacketSize   :0x0040,"     &
        "bInterval        :0x00}]}]}]," &


In this case, the elements within the endpoints object have no tag. Tags can, in
fact, be omitted, and all elements can be accessed by their position, starting
from 0.

.. code-block:: vhdl

    report "endpoint : " &
        string'(descriptor**".configurations[0].interfaces[0].endpoints[1]");

The snippet above should output the element at position 1 of endpoints.
Configurations and interfaces are also objects whose elements lack tags. While
tags can be added for self-documentation, functions used to build the USB
descriptor memory blocks won't use them, as those functions access element by
position.

===============
Greetings World
===============

The next example demonstrates accessing elements by position. The function
prints the message if it is not null and returns true; otherwise, it returns
false. The loop inside the process will run until the print function returns
false.

.. code-block:: vhdl
    :caption: testbench.vhd

    use work.hdo.all;

    library ieee;
    use ieee.std_logic_1164.all;

    entity testbench is
    end;
    
    architecture hdo_tb of testbench is
        function print (
            constant mesg : string)
            return boolean is
        begin
            if mesg'length=0 then
                return false;
            end if;
            report mesg;
            return true;
        end;
        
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
            variable i : natural;
        begin
            i := 0;
            while print(helloworld**i) loop
                i := i + 1;
            end loop;
            wait;
        end process;
    end;
    
The output of this code is:

.. code-block:: text

    testbench.vhd:17:9:@0ms:(report note): hello world
    testbench.vhd:17:9:@0ms:(report note): hola mundo
    testbench.vhd:17:9:@0ms:(report note): Bonjour le monde
    testbench.vhd:17:9:@0ms:(report note): Hallo Welt
    testbench.vhd:17:9:@0ms:(report note): zdravo svijete
    testbench.vhd:17:9:@0ms:(report note): Ciao mondo
    testbench.vhd:17:9:@0ms:(report note): olá mundo


The double star operator accepts an integer as its second argument to return the
element at that position. This acts as a shortcut, allowing you to avoid a more
complex expression like '[' & natural'image(i) & ']', and it is also more
readable.

.. code-block:: vhdl

    while print(helloworld**i) loop

************************
Returning multiple value
************************

VHDL requires the definition of a record type to return multiple values. This
proves quite annoying when only a single function needs to do so, and the
situation worsens considerably if these cases are frequent.

This function needs to return three different values. Instead of defining a
record type that would be used solely by this function, an HDO object is
returned instead.

.. code-block:: vhdl

    function section_layout (
        constant description : string;
        constant max_length  : natural := 1024)
        return string;

The object to be returned is built directly within the return instruction, as
shown here

.. code-block:: vhdl

        return
            "{" &
                "content:0x" & to_string(content(0 to pos-1), 16) & "," &
                "length:"    & natural'image(n)                   & "," &
                "table:["    & table(1 to table_pos-1) & "]"      &
            "}";
    end;

The returned object is assigned to the constant layout. Then, the element
content is converted into std_logic_vector and loaded into section_content.


.. code-block:: vhdl

    constant layout : string := section_layout(sections);
    constant section_content : std_logic_vector := layout**".content";


section_content is then used as the data for the bitrom parameter of the ROM component.


.. code-block:: vhdl

    data_e : entity hdl4fpga.rom
    generic map (
        bitrom => section_content)
    port map (
        addr => descriptor_addr, 
        data => descriptor_data);

*************
Compile times
*************

Compile times are important, and the most extensive use of objects within
HDL4FPGA is found in the usbdev project. To test this, Lattice Diamond and
Quartus WEB, which are among the mentioned synthesis tools, have been selected.
This selection is due to the usbdev project having been created for those platforms.

The workstation used for testing this project is configured with an i7-12700KF
processor and 16GB of DDR4 3200 RAM.

===============
Lattice Diamond
===============

All previously compiled files are removed, and the target board is the
radiona.org ULX3S 12F, which features an ECP5-12F onboard. Below are the command
being run and the output of the time command. This project also includes a
monitor system. This system affects the synthesis time.

.. code-block:: bash

    rm -rf ser_debug
    time make ser_debug

According to the time command, it takes 46.5 seconds to generate the bitfile

.. code-block:: text

    real    0m38.870s
    user    0m30.461s
    sys     0m0.897s

================
Quartus WEB 13.0
================

All previously compiled files are removed, and the target is
Altera-Cyclone-II-FPGA, which features an Ep2c5t144 onboard. Below are the
command being run and the output of the time command. This project does not
include the monitor system that affects the synthesis time

.. code-block:: bash

    rm -rf output_files simulation incremental_db db
    time quartus_sh --flow compile acyiib

According to the time command, it takes 16.5 seconds to generate the bitfile

.. code-block:: text

    real    0m16.541s
    user    0m13.414s
    sys     0m0.620s

=========================
The other synthesis tools
=========================

The HDO package is also compatible with Xilinx ISE 14.7 and Vivado, though no
usbdev project was specifically created for these tools. Instead, a graphics
project was used to conduct a compatibility test. Due to the graphics project's
complexity, it takes too much time; therefore, the HDO package must be disabled
to determine its impact on synthesis time. This disabling, however, requires
extensive core rewriting. The graphics project itself utilizes sdram_ctlr, which
also makes extensive use of HDO objects.

**********
Conclusion
**********

VHDL-1987 compatibility remains an important deployment goal, but direct
validation of the maintained Codex source is currently performed with
VHDL-93 and later. VHDL-87 users should use the repository preprocessing flow
and verify the result with their selected simulator or synthesis tool. Tool
support for particular VHDL constructs still varies between vendors.

The compile times observed with the tested tools do not appear to be
significantly affected. Nevertheless, a code rewrite should be conducted for
more thorough testing.

This seems to be an Easter Egg of VHDL, hidden since 1987

**********
HDO syntax
**********

.. code-block::

   hdo    : [ tag ':' ] value  key 
          : hdo { '=' hdo }
          ;

   key    : '.' tag
          | '[' tag ']'
          | '{' tag '}'
          ;

   value  : string
          | integer
          | real
          | list
          ;
   
   list   : '[' { value ',' } value ']';
          | '{' { value ',' } value '}'
          | value
          ;
   
   tag    : string
          | natural
          ;
