## Update `NodeJS` to `>= 4.1.0`
The newest version of node is available on [nodejs.org](https://nodejs.org/). We recommend to use a Node Version Manager such as [`n`](https://github.com/tj/n) or [`nvm`](https://github.com/creationix/nvm).

## Update `MongoDB` to `>= v3.0`
Available for download on [mongodb.org](https://www.mongodb.org/).

## Database scripts
First of all, make sure to do a backup of your database:
```
mongodump -h <host>:<port> -d <db-name> -u <db-user> -p <db-pass> -o <backup-destination-folder>
```

### Rename collection `laws` to `topics`

In a MongoDB shell please type the following:

```
db.laws.renameCollection('topics')
```

### Update comments
In a MongoDB shell:

```js
db.comments
  .update({ context: 'summary' },
    { $set: { context: 'body' } }, 
    { multi: true })

db.comments
  .update({ context: 'law' },
    { $set: { context: 'topic' } },
    { multi: true })
```

## Update `Notifier`
As of `1.0` the `Notifier` can be used as a standalone server (the way that you probably have it right now) or as an embebed app super easy to configure.

To continue using your standalone [`DemocracyOS/notifier-server`](https://github.com/DemocracyOS/notifier-server/releases) simply update it to `>= 1.0.0`.

If you want to use the embebed notifier, first tear down your `notifier-server`, and then simply configure the [config values](https://github.com/DemocracyOS/app/blob/1.0.0/docs/configuration.md#embebed-notifier-server).
