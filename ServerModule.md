# Server module

Here are the definitions of the Server module:

## Server.mimes

A struct containing the minime types for diffrents data type. For example `Server.mimes.html` is equal to "text/html".

## (Server.start routes)

Start a server by taking an array of pairs whose first value is the string representign the route 
and the second value is a function that takes no parameters a renturns a struct with a property `content` 
holding the page content and a property `type` hodling the mime type. You can also use
of the function `Server.response` to buiild such struct.

## (Server.response content type)

Builds a struct with property `content`=content and `type`=type.