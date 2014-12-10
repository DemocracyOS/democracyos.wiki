## `laws` unique key constraint
A constraint in the `laws` collection should be removed in order to completely fix [#472](https://github.com/DemocracyOS/app/issues/472). Run this command in a mongoDB console:
```js
db.laws.dropIndex({ "state": 1, "lawId": 1 })
```
If the command succeeds, you'll see the following message:
```js
{ "nIndexesWas" : 12, "ok" : 1 }
```
(the important thing there is that `"ok"` must be `1`; the `nIndexesWas` value may vary).