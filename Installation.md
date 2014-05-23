### Requirements
* [MongoDB](http://www.mongodb.org/downloads)
* [NodeJS & NPM](http://nodejs.org/download)
* [Git](http://git-scm.com/downloads) - If you're running OS/X or Unix you probably already have it. Run `git --version` in a terminal prompt to check. If you're on github and don't have `git`, [you're doing it wrong](http://knowyourmeme.com/memes/youre-doing-it-wrong).
* [Make](http://www.gnu.org/software/make/) - Again, you probably already have this if not on Windows

##### Notes:
* Running in a windows environment is not currently supported. If on windows, try out [Cygwin](http://www.cygwin.com/) or a *nix VM.
* On Ubuntu 13 and 14, install the package "node-legacy" for NodeJS.

### For Unix and OS/X users
1. **Downloading:** [Fork and/or clone](http://help.github.com/articles/fork-a-repo) or even just download this repository.
2. **Launching the application:** Run `make` from this project's path.

### For others
1. **Downloading:** Fork and/or clone or even just download this repository.
2. **Installing node dependencies:** Run `npm install` from this project's path.
3. **Installing client dependencies and config:** Run `node ./bin/dos-install -c` from this project's path.
4. **Building client's assets:** Run `node ./bin/dos-build` from this project's path. 
5. **Launching the application:** Run `make run` or `NODE_PATH=. node app.js`. (**Note:** or just `export NODE_PATH=.` or `set NODE_PATH=.`)

**Note:** Check [Environments and config files](https://github.com/DemocracyOS/app/wiki/Environments-and-config-files) and [Config module](https://github.com/DemocracyOS/app/wiki/Config-module) for more information about `config settings`.