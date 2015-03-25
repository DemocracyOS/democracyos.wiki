Note i did this off the top of my head after getting it working, there could be a typo so if something doesn't work then help fix this up

## Requirements

To get started with DemocracyOS, you will need to have installed:

**[MongoDB](http://www.mongodb.org/downloads) open-source document database.**
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 7F0CEB10
echo "deb http://repo.mongodb.org/apt/ubuntu "$(lsb_release -sc)"/mongodb-org/3.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.0.list
sudo apt-get update
sudo apt-get install -y mongodb-org
sudo mkdir /data/db _(just in case your mongo install didn't create this folder)_
sudo chown enteryourusername /data/db -R _(change the permissions so you can write to it, your username by defualy is right there in the terminal before the @ symbol)_

**[NodeJS & NPM](http://nodejs.org/download) platform.**
sudo apt-get install nodejs (This should be fine as long as you don't have the other node package, if you run into issues install node-legacy )
sudo ln -s /usr/bin/nodejs /usr/bin/node _(sets up a symbolic link so make finds node)_

**[Git](http://git-scm.com/downloads) distributed version control system to get**
sudo apt-get install git

**[Make](http://www.gnu.org/software/make/) build automation utility.**
sudo apt-get install make

**[OpenSSL](https://www.openssl.org/related/binaries.html) in case you want to generate SSL certificates.**

### Git Ready

When our system builds it grabs a large number of different dependencies from GitHub, unfortunately GitHub only allows you to grab 60 an hour as an anonymous guest (but 5000 if you are a user). 
1. If you don't have an account you will need to [create one](https://github.com/join)
2. Then [generate an application token](https://github.com/settings/applications) with the same name as your github username. Keep a copy of the string generated or you'll have to repeat this step.
3. sudo gedit ~/.bashrc
4. Add the following to the bottom of the file
export GITHUB_USERNAME="yourgithubusername"
export GITHUB_PASSWORD="tokenstringgeneratedbygithub"

## Install
1. Navigate to the directory you want to install to, find the latest released version of DemocracyOS
2. git clone https://github.com/DemocracyOS/app.git
3. git checkout _thelatestreleasesname_
4. cp config/sample.json config/development.json _(You may need to edit this development.json file for your server, but it will often build by default)_
5. sudo service mongod start _(make sure mongodb is ready)_

## Running

1. In the root directory of your application `make run`
2. Navigate to `http://localhost:3000/`

## Loading sample data

In order for you to see a fully working deployment, you *will* need some sample data. This can be achieved by either of these approaches:
* Manually [load sample fixtures](https://github.com/DemocracyOS/app/wiki/Load-fixtures) bundled with DemocracyOS.
* Setup and access the [administration module](https://github.com/DemocracyOS/app/wiki/Admin-module).