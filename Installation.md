### Requirements
* [MongoDB](http://www.mongodb.org/downloads)
* [NodeJS & NPM](http://nodejs.org/download)
* [Git](http://git-scm.com/downloads) - If you're running OS/X or Unix you probably already have it. Run `git --version` in a terminal prompt to check. If you're on github and don't have `git`, [you're doing it wrong](http://knowyourmeme.com/memes/youre-doing-it-wrong).
* [Make](http://www.gnu.org/software/make/) - Again, you probably already have this if not on Windows

##### Notes:
* Running in a windows environment is not currently supported. If you know [docker](https://www.docker.io/) or [vagrant](http://www.vagrantup.com/) lend us a hand and [PR](http://help.github.com/articles/using-pull-requests) a fix :)
* Check your [environment varialbes](https://github.com/DemocracyOS/app/wiki/Environment-variables) and read  [Environments and config files](https://github.com/DemocracyOS/app/wiki/Environments-and-config-files) if something's not working.

## Developers (Unix and OS/X)
1. **Downloading:** [Fork and/or clone](http://help.github.com/articles/fork-a-repo) or even just download this repository.
2. **Launching the application:** Run `make` from this project's path.

## Production server
1. **Downloading:** [Fork and/or clone](http://help.github.com/articles/fork-a-repo) or even just download this repository.
2. Configure your [environment varialbes](https://github.com/DemocracyOS/app/wiki/Environment-variables) for your production enviroment; the most important being `NODE_ENV` set to `production`.
3. **Launching the application:** Set MongoDB as a service and run `node ./bin/dos-install && node ./bin/dos-config && node ./bin/dos-build && node index.js` from the project's path on startup.

#### Specific OS notes
* Check [this very detailed guide](https://github.com/okfn-brasil/democracyos/wiki/Install) if on Ubuntu 10 LTS.
* On Ubuntu 13 and 14, or lower, install the package `node-legacy` for NodeJS.

## Sample data
In order for your environment to work properly, you *will* need some sample data. This can be achieved by either of these approaches:
* Manually [load sample fixtures](https://github.com/DemocracyOS/app/wiki/Load-fixtures) bundled with DemocracyOS.
* Setup and access the [administration module](https://github.com/DemocracyOS/app/wiki/Admin-module).