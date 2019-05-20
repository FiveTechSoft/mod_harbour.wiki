```
#command ? [<cText>] => AP_RPuts( '<br>' [ + <cText>] )
#command ?? <cText> => AP_RPuts( <cText> )
#command @> [<cText>] => AP_RPuts( [<"cText"> +] hb_OsNewLine() )
#xcommand RAWTEXT => #pragma __cstream|AP_RPuts(%s)

#define CRLF hb_OsNewLine()
```