DemocracyOS 1.0 has not been released yet, but we'll be writing all the migration scripts here.

In DemocracyOS 1.0 `citizen` model has been renamed to `user`, and so has the MongoDB `citizen`'s collection.

In order to rename it, run the following scripts in your mongo console:

```
db.citizens.renameCollection('users');
```