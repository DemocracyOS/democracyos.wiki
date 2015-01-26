Starting with [version 0.10.0](https://github.com/DemocracyOS/app/releases/tag/0.10.0) DemocracyOS supports:

* [`TLS`](http://en.wikipedia.org/wiki/Transport_Layer_Security) encryption via [`HTTPS`](http://en.wikipedia.org/wiki/HTTP_Secure). Learn how to enable `TLS` on [our `HTTPS` wiki page](https://github.com/DemocracyOS/app/wiki/HTTPS).
* [Jason Web Token](http://jwt.io/)-powered session handling.

Additionally, we support two new languages:
* Ukrainian (thanks [@tarasdudar](https://github.com/tarasdudar)!)
* Galician (thanks [@dalareo](https://github.com/dalareo) and [@diegomestizo](https://github.com/diegomestizo)!)

## BREAKING
Breaking changes with all previous versions has been introduced:
* Renamed `citizens` db collection to `users`.
* Added the required `JWT_SECRET` config setting.


#### DB collection rename

There are two ways you can adress this:

**NOTE**: I'd suggest you back-up your db before doing anything; you can do this easily with [`mongodump`](http://docs.mongodb.org/manual/reference/program/mongodump/). We're completely unresponsible for any data loss you may suffer.

1. Rename your collection (recommended):
  1. Connect to your db with the `mongo` CLI
  2. Rename the collection with `db.citizens.renameCollection('users')`
  3. ???
  4. Profit!

**REMEMBER** when doing this, to update your `db.aliases` config under your [DemocracyOS/notifier](https://github.com/DemocracyOS/notifier) deployment!

2. Add `{ collection: 'citizens' }` to the `models/user.js` mongoose Schema.


#### JWT secret config setting

This one's easy: just add the required `JWT_SECRET` config setting as an environment variable or under `secret` in your config file). The value can be any string. We use `MD5` hashes of funny phrases.