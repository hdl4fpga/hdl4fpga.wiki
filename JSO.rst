```
tag    : string ;

object : [ tag ':' ] value { key } ;

value  : string
       | list
       ;

list   : '[' { object ',' } object ']';
       | '{' { object ',' } object '}'
       ;

key    : '.' tag
       | '[' tag ']'
       | '{' tag '}'
       ;
```