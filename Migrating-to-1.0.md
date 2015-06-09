#Migration scripts
`summary` field was renamed to `body`(#901). For backwards support you have to run:
```
db.topics
  .find({})
  .snapshot()
  .forEach(function (e) {
    e.body = e.summary;
    delete e.summary;
  });
```