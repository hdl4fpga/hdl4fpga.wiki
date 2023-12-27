```
tag    : string ;

object : [ tag ':' ] value { key } ;

value  : string
       | list
       ;

list   : '[' { object ',' } object ']';
       | '{' { object ',' } object '}'
       ;

key    : { key } key
       | '.' tag
       | '[' tag ']'
       | '{' tag '}'
       ;
```