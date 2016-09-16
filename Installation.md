This is a quick reference to get DemocracyOS up and running.

- [Requirements](#requirements)
  - [Notes](#notes)
- [Install](#install)
  - [Unix and OS/X](#unix-and-osx)
- [Running](#running)
  - [Running in a production environment](#running in a production environment)
  - [OS specifics](#os specifics)
- Load data either through the [admin module](https://github.com/DemocracyOS/app/wiki/Admin-module) or by [loading fixtures](http://github.com/DemocracyOS/app/wiki/Load-fixtures)
- [Troubleshooting](#troubleshooting)
- [Let us know](#let-us-know)

## Requirements

To get started with DemocracyOS, you will need to have installed:

* [MongoDB](http://www.mongodb.org/downloads) open-source document database.
* [NodeJS & NPM](http://nodejs.org/download) platform.
* [Git](http://git-scm.com/downloads) distributed version control system. If you're on github and don't have `git`, [you're doing it wrong](http://knowyourmeme.com/memes/youre-doing-it-wrong).
* [Make](http://www.gnu.org/software/make/) build automation utility.
* [OpenSSL](https://www.openssl.org/related/binaries.html) in case you want to generate SSL certificates.

### Notes

DemocracyOS uses [ComponentJS](https://github.com/componentjs/component), a frontend package manager and build tool that grabs its dependencies from GitHub repositories. Due a GitHub quota limitation with anonymous requests, you may get a build error when running the initial `make`. If you run into this issue, just follow the instructions from [Component - Required Authentication](https://github.com/component/guide/blob/master/changelogs/1.0.0.md#required-authentication), as instructed in the error logs). **YOUR CODE WILL NOT BUILD IF YOU DON'T CONFIGURE THIS**

Running on **Windows** environment is not currently supported. If you happen to be familiar with [Docker](https://www.docker.io/) or [Vagrant](http://www.vagrantup.com/), please lend us a hand and submit a [PR](http://help.github.com/articles/using-pull-requests) so we can collaborate on a solution for this.

Finally, check your [environment variables](https://github.com/DemocracyOS/app/wiki/Environment-variables) and read [Environments and config files](https://github.com/DemocracyOS/app/wiki/Environments-and-config-files) if something is not working properly.

When building [node-gyp](https://github.com/nodejs/node-gyp), make will fail throwing an error about python >= 3.0.0 not being supported. If you run python3 on your system, please pass the following command in your shell: `$ npm config set python /path/to/executable/python2.7`

## Install

### Unix and OS/X

- [Fork](http://help.github.com/articles/fork-a-repo) or download this repository.
- `cd` to the project's location
- Based on the `defaults.json` create your own configuration with the values you need to everride (`e.g. config/development.json`)
- Make sure MongoDB is running and reachable as configured in `config/development.json`.
- Set the environment variable `NODE_PATH` with value: `.`.
- Make sure to set `GITHUB_USERNAME` & `GITHUB_PASSWORD` according to the following [guide](https://github.com/componentjs/guide/blob/master/component/getting-started.md#configuring-github-access)
- Install, Config and run the [Notifier Server](https://github.com/DemocracyOS/app/wiki/Notifications).
- From the root path, run `make`. (where is the Makefile)
- For users behind corporate proxy, its recommended to redirect git clone to https (git config --global url."https://".insteadOf git://) and set properly http and https proxy env



## Running

Once DemocracyOS components and dependencies are installed, you can start the application like this:

`make run`

Take a look at the [Makefile](https://github.com/DemocracyOS/app/blob/master/Makefile) for more information about the possible tasks you can run.

You can check the current Democracy OS version running on `http://localhost:3000/api`

### Using SSL

In case you want to use SSL in your dev environment (it's disabled by default), you'll need to have proper certificate files.
We ship a script that generates the needed files. Just run the following command in the source path:
```
NODE_PATH=. node bin/dos-ssl
```

Then modify your configuration file by changing the `protocol` property to `https` and run it normally.

#### A note on using port 443

The default configuration file make the app listens to port 443 to handle SSL connections. In some OSs, a normal user cannot perform this operation, and you are likely to get this error:
```
events.js:72
       throw er; // Unhandled 'error' event
             ^
Error: bind EACCES
   at errnoException (net.js:904:11)
   at net.js:1072:30
   at Object.37:1 (cluster.js:594:5)
[...]
```

To solve it without being root (that is always a bad idea), you can change the `ssl.port` value in your configuration file to another port, say `4443`.

### Running in production environment

1. Configure your [environment variables](https://github.com/DemocracyOS/app/wiki/Environment-variables) for production; specifically, set `NODE_ENV` to `production`
2. Set your MongoDB instance to run as a service.
3. Install and Config the [Notifier Server](https://github.com/DemocracyOS/app/wiki/Notifications).
4. From the project's root path, you need to run `make` or:
  1. `npm install` to install node dependencies.
  2. `node ./bin/dos-install && node ./bin/dos-build && node index.js` to build and run the app. Don't run as `sudo`.

If something goes wrong you can always go back to a clean slate running `make clean`. If you're running other node services in the same server and you can't compromise `NODE_PATH` as an env variable, just prepend `NODE_PATH=.` to the build & run command.

### OS specifics

* Check [this very detailed guide](https://github.com/okfn-brasil/democracyos/wiki/Install) if you're on Ubuntu 10 LTS.
* On Ubuntu 14/13/lower, install the package `node-legacy` for NodeJS.
* Check [this guide](https://github.com/DemocracyOS/app/wiki/Running-as-a-service) on how to run DemocracyOS as a service.

## Loading sample data

In order for you to see a fully working deployment, you *will* need some sample data. This can be achieved by either of these approaches:
* Manually [load sample fixtures](https://github.com/DemocracyOS/app/wiki/Load-fixtures) bundled with DemocracyOS.
* Setup and access the [administration module](https://github.com/DemocracyOS/app/wiki/Admin-module).

## Troubleshooting

### Random error downloading components
**Symptom**: You did `make` and randomly got this error while downloading components:
```
fatal : no remote found for dependency "<dependency name>". Visit http://component.github.io/troubleshooting for help.
```

or a *timeout* error.

**Solution**: Refer to this page or do the following:

1. Generate a personal access token [here](https://github.com/settings/applications).

2. Edit or create `~/.netrc` and append the following:

  ```bash
  machine api.github.org
    login yourgithublogin
    password agianthashthatgithubgenerates
  ```

3. Append the following to `~/.bashrc` and `~/.zshrc` (if exists):

   ```
export GITHUB_USERNAME="yourgithublogin"
export GITHUB_PASSWORD="agianthashthatgithubgenerates"
   ```

4. Restart your computer.


## Let us know!
Don't forget to email Mair Williams (mair [at] democracyos.org) or Pia Mancini (pia [at] democracyos.org) if you are launching live instances of DemocracyOS so we can help you with communication from our networks. It's also easier for us to let you know about new features and progress if we know who's running the instances.