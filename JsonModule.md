# Json module

Here are the definitions of the Json module:

## (Json.parse text)

Parses a string `text` in the json format and returns the equivalent values. 

## (Json.serialize value)

Transforms a value into its json representation.

Only thoses types are supported and others will thow a error :

- Int
- Float
- String
- Bool
- Array
- Struct
- Unit (converted into null)