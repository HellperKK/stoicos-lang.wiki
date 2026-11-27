# DB module

Here are the definitions of the DB module:

## (DB.connect dbPath)

Creates and return a module holing aconnection to a sqlite database with the path `dbPath`. The module holds the followinf definitions :

### (module.request query params)

Makes a request through the stored connection with the possibility to have parameters to insert data that will be escaped and quoted, ideal for handling untrusted data like user input.