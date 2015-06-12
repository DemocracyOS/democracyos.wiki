# .bin/dos-translate
It's a little tool/command to help us maintain translations files.

### Usage
From the terminal, you have to be standing on the project root, and run:

`bin/dos-translate <command> <parameters>`

If the error `Error: Cannot find module ...` appears run it this way:

`NODE_PATH=. bin/dos-translate <command> <parameters>`

### Available commands
To see all the available commands just run `bin/dos-translate`

### TODOs
* Migrate to an external library
* Add Bing translation API (Has more free quota than Google API)
* Fix `NODE_PATH` error
