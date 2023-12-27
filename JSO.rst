.. contents:: 
   :depth: 2

Description
===========

`JSO <https://github.com/hdl4fpga/hdl4fpga/tree/snapshot/library/basic/jso.vhd>`_ is
a standalone VHDL package that facilitates the extraction of substring values.
The string syntax is similar to JavaScript object. 

Example:

```vhdl
process 
begin
	report "VALUE -> " & resolve("[ 0, [ tag2 : abcde, tag3 : 12345 ]] [1]['tag3']");
	wait;
end process;
```

Return value

```
VALUE : 12345
```

JSO syntax
----------

```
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
```