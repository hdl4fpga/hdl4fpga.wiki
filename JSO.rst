Description
===========

.. code-block:: vhdl
   :linenos:

   process 
   begin
   	report "VALUE : " & ''' & resolve("tag1 : [ 0, [ tag2 : abcde, tag3 : 12345 ]][1]['tag3']") & ''';
   	wait;
   end process;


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