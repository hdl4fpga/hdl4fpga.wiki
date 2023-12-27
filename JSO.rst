```
value  : string
       | list
       ;


list   : '[' { object ',' } object ']';
       | '{' { object ',' } object '}'
       ;


object : [ tag ':' ] value { key } ;


key    : '.' tag
       | '[' tag ']'
       | '{' tag '}'
       ;


tag    : string ;
```