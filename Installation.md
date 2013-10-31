### Requirements
* [MongoDB](http://www.mongodb.org/downloads)
* [NodeJS & NPM](http://nodejs.org/download)
* [Component](http://github.com/component/component/wiki) `npm install -g component`

### For Unix Users
1. Fork and/or clone or even just download this repository.
2. Set your configuration keys for twitter and facebook on `./config` (Check out documentation below).
3. Run `make` or `make install && make run` in the root of this application.

### For others
1. Fork and/or clone or even just download this repository.
2. Set your configuration keys for twitter and facebook on `./config` (Check out documentation below).
3. Run `npm install` in the root of this application.
4. Run `component install` in the root of this application. (Or `./node_modules/component/bin/component install`)
5. Run `make run` or `NODE_PATH=. node app.js`.

### Development Settings
In order to install a development instance of this applications, you need to:

1. `cp config/sample.json config/development.json` into this very directory
2. Set `NODE_ENV` environment variable to `development`
3. Then set the following configuration variables:

### Testing Settings
In order to install a testing instance of this applications, you need to:

1. `cp config/sample.json config/testing.json` into this very directory. 
2. Set `NODE_ENV` environment variable to `testing`
3. Then set the following configuration variables:


### Production Settings
In order to install a production instance of this applications, you need to:

1. `cp config/sample.json config/production.json` into this very directory. 
2. Set `NODE_ENV` environment variable to `production`
3. Then set the following configuration variables:


### Heroku-like or git-powered deploy platform settings
In order to install this application you should set the following config services:

#### MongoDB
* MONGOHQ_URL: MongoDB add-on database url

#### Basic Auth
* BASIC_USERNAME: Username for basic auth.
* BASI_PASSWORD: Password for basic auth.

#### Mandrill Configuration
* MANDRILL_MAILER_KEY: Mandrill's API key. Eg: `klomFRs7MWASlosCa2q6Y`
* MANDRILL_MAILER_FROM_NAME: Name of the "from" of emails. Eg: `DemocracyOS`
* MANDRILL_MAILER_FROM_EMAIL: Email of the "from" of emails. Eg: `info@democraciaenred.org`