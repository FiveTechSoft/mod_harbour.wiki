```
#command ? [<cText>] => AP_RPuts( '<br>' [ + <cText>] )
#command ?? <cText> => AP_RPuts( <cText> )
#command @> [<cText>] => AP_RPuts( [<"cText"> +] hb_OsNewLine() )
#xcommand RAWTEXT => #pragma __cstream|AP_RPuts(%s)

#define CRLF hb_OsNewLine()
```

***
```
#xtranslate text into <v> [<rst:reset>]   => #pragma __text|<v>+=harbour_var(%s);if(<.rst.>,<v>:="",)
```
***
