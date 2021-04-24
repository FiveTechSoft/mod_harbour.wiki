## mod_harbour fastCGI

| Name  | Description | Example |
| ------------- | ------------- | ------------- |
| [MH_Body()](function_MH_Body()) | Returns the request body as a string | ... |
| [MH_Echo( uValue )](function_MH_Echo()) | Sends a value, converted into a string, to the client. Returns nil | ... |
| [MH_FileName() --> cFileName ](function_MH_FileName()) | returns the filename.prg provided to Apache by the client | ... |
| [MH_Query() --> cArgs ](function_MH_Query())  | returns the args provided to Apache by the client if any | ... |
| [MH_Method()](function_MH_Method())  | returns "GET" or "POST" according to the client request | ... |
| [MH_UserIP() --> cUserIP ](function_MH_UserIP())  | returns the IP, as string, of the client | ... |
| [MH_HeadersIn() --> Hash ](function_MH_HeadersIn())  | returns a hash with all headers pairs, key and value | ... |
| [MH_GetPairs() --> Hash ](function_MH_GetPairs())  | returns a hash with all GET pairs, key and value | ... |
| [MH_PostPairs() --> Hash ](function_MH_PostPairs())  | returns a hash with all POST pairs, key and value | ... |
| [MH_SetContentType( cType )](function_MH_SetContentType())  | sets the type of the response page | ... |
| [MH_MWrite( cKey, cValue )](function_MH_MWrite())  | sets a shared key value for all instances | ... |
| [MH_MRead( cType )](function_MH_MRead())  | reads a shared key value for all instances | ... |

## Apache API

| Name  | Description | Example |
| ------------- | ------------- | ------------- |
| [AP_Body()](function_AP_Body()) | Returns the request body as a string | ... |
| [AP_RPuts( uValue )](function_AP_RPuts()) | Sends a value, converted into a string, to the client. Returns nil | ... |
| [AP_FileName() --> cFileName ](function_AP_FileName()) | returns the filename.prg provided to Apache by the client | ... |
| [AP_Args() --> cArgs ](function_AP_Args())  | returns the args provided to Apache by the client if any | ... |
| [AP_Method()](function_AP_Method())  | returns "GET" or "POST" according to the client request | ... |
| [AP_UserIP() --> cUserIP ](function_AP_UserIP())  | returns the IP, as string, of the client | ... |
| [AP_HeadersIn() --> Hash ](function_AP_HeadersIn())  | returns a hash with all headers pairs, key and value | ... |
| [AP_GetPairs() --> Hash ](function_AP_GetPairs())  | returns a hash with all GET pairs, key and value | ... |
| [AP_PostPairs() --> Hash ](function_AP_PostPairs())  | returns a hash with all POST pairs, key and value | ... |
| [AP_SetContentType( cType )](function_AP_SetContentType())  | sets the type of the response page | ... |

## mod API

| Name  | Description | Example |
| ------------- | ------------- | ------------- |
| [Execute( cCode, ... )](function_Execute()) | Compiles and executes PRG code, using optional ... parameters (compilation flags) | ... |
| [ValToChar( uValue )](function_ValToChar()) | Turns any value into a string | ... |
| [GetErrorInfo( oError )](function_GetErrorInfo()) | returns all the oError info as a multiples lines string | ... |
| [InlinePRG( cText )](function_InlinePRG()) | search for <prg? ... ?> blocks and execute them, replacing them with the returned value |
| [LoadHrb( cHrbFileName )](function_LoadHrb()) | load a HRB file. It can be used as a "meta" command too // {% ... %} |
| [MRead( cName )](function_MRead()) | it loads a shared memory block by its name | ? MRead( "pwd" )
| [MWrite( cName, cText )](function_MWrite()) | it creates a new shared memory block given a name and some content | MWrite( "pwd", "my password" ) |
| [ReplaceBlocks( @cCode, [cStartBlock], [cEndBlock] )](function_ReplaceBlocks()) | locates some blocks and macro evaluate them and returns .T. if blocks found and replaced | ... |
| [PathBase( [cPathFileName] )](function_PathBase()) |  returns the computer folder where the app is located, or where a file is located | ... |
| [PathUrl()](function_PathUrl()) |  returns the url of the app | ... |
| [Include( [cPathFileName] )](function_Include()) | includes a file from the computer relative to where the app is located | ... |
| SetCookie( cName, cValue, [nSecs], [cPath], [cDomain], [lHttps], [lOnlyHttp] ) | creates a cookie | ... |
| GetCookies() | retrieves all cookies as a hash | ... |
| ModBuildDate() | retrieves mod_harbour build date | ... | 
