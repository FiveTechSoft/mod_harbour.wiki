```
#command ? [<cText>] => AP_RPuts( '<br>' [ + <cText>] )
#command ?? <cText> => AP_RPuts( <cText> )
#command @> [<cText>] => AP_RPuts( [<"cText"> +] hb_OsNewLine() )
#xcommand RAWTEXT => #pragma __cstream|AP_RPuts(%s)

#define CRLF hb_OsNewLine()
```
***
```
#xcommand TEMPLATE => #pragma __cstream | AP_RPuts( Template( %s ) ) 

function Main()

   TEMPLATE
     Test<br>
     <?prg Time() ?><br>
     Otro<br>
     <?prg DToC( Date() ) ?><br>
     Si, ok<br>
   ENDTEXT  

return nil

function Template( cText )

   local nStart, nEnd, cCode

   while ( nStart := At( "<?prg", cText ) ) != 0
      nEnd = At( "?>", SubStr( cText, nStart + 5 ) )
      cCode = SubStr( cText, nStart + 5, nEnd - 1 )
      cText = SubStr( cText, 1, nStart - 1 ) + &( cCode ) + SubStr( cText, nStart + nEnd + 6 )
   end 
   
return cText
```
***
```
#xtranslate text into <v> [<rst:reset>]   => #pragma __text|<v>+=harbour_var(%s);if(<.rst.>,<v>:="",)

function harbour_var( cText )

	local cType := "C"
	local cExpr := ""
	local aTags := { "[(", ")]" }
	local uContain
	
	while aTags[1] $ cText

		cExpr := substr( cText, at( aTags[1], cText )+2, at( aTags[2], cText ) - at( aTags[1], cText )-2 )
		uContain := eval( &( "{||" +cExpr+ "}" ) )
		cType := valtype( uContain )

		do case
			case cType == "N"
				uContain := alltrim( str( uContain ) )
			case cType == "D"
				uContain := dtoc( uContain )
			case cType == "L"
				uContain := if( uContain, ".T.", ".F." )
		endcase

		cText := strtran( cText, aTags[1]+cExpr+aTags[2], uContain, 1 )

	end while

return cText
```

Example:
```
private cName := "Antonio!"
cHTML := ""
text into cHTML
<div> It is a test </div>
[( version() )]
[( cName )]
endtext
? cHTML
```
***
