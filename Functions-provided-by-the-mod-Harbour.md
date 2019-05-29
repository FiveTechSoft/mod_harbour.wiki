## Apache API

| Name  | Description | Example |
| ------------- | ------------- | ------------- |
| [AP_RPuts( uValue )](function_AP_RPuts()) | Sends a value, converted into a string, to the client. Returns the number of bytes sent or -1 if there is an error | ... |
| [AP_FileName()](function_AP_FileName()) | returns the filename.prg provided to Apache by the client | ... |
| [AP_Args()](function_AP_Args())  | returns the args provided to Apache by the client if any | ... |
| [AP_Method()](function_AP_Method())  | returns "GET" or "POST" according to the client request | ... |
| [AP_UserIP()](function_AP_UserIP())  | returns the IP, as string, of the client | ... |
| [AP_HeadersIn()](function_AP_HeadersIn())  | returns a hash with each headers pair, key and value | ... |

## mod API

| Name  | Description | Example |
| ------------- | ------------- | ------------- |
| [Execute( cCode, ... )](function_Execute()) | Compiles and executes PRG code, using optional ... parameters (compilation flags) | ... |
| [ValToChar( uValue )](function_ValToChar()) | Turns any value into a string | ... |
| [GetErrorInfo( oError )](function_GetErrorInfo()) | returns all the oError info as a multiples lines string | ... |