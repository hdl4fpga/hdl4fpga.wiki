```vhdl
process
```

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