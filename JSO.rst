.. contents:: 
   :depth: 2

Description
===========

JSO is a standalone vhdl package to extract substring values. The string expression es closely related to javascript object. 


```vhdl
process 
begin
	report "VALUE -> " & resolve("[ 0, [ tag2 : abcde, tag3 : 12345 ]][1]['tag3']");
	wait;
end process;
```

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