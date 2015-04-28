## Server

### Development
Run `NODE_ENV=development node ./bin/dos-install -c -C` to pre-populate a `config/development.json`. Then edit it with environment's custom settings. 

### Test
Run `NODE_ENV=test node ./bin/dos-install -c -C` to pre-populate a `config/test.json`. Then edit it with environment's custom settings. 

### Production
Run `NODE_ENV=production node ./bin/dos-install -c -C` to pre-populate a `config/production.json`. Then edit it with environment's custom settings. 

## Client
Client side config module is built dynamically from `./config/<environment>.json` file. It will only expose the config settings listed under `client` key at the very same `./config/<environment>.json` file. This is done at [`/lib/config/client.js`](https://github.com/DemocracyOS/app/blob/master/lib/config/client.js)