#Migration scripts
```
db.topics.find({}).snapshot().forEach(function (e) { e.body = e.summary; delete e.summary });
```