## Database scripts

### Rename collection `laws` to `topics`
In a MongoDB shell please type the following:
```
db.laws.renameCollection('topics')
```

### Rename field `summary` to `body`(not applicable)
`summary` field was renamed to `body` ([#901](https://github.com/DemocracyOS/app/issues/901)). For backwards support you have to run in a MongoDB shell:
```js
db.topics
  .find({})
  .snapshot()
  .forEach(function (e) {
    e.body = e.summary
    delete e.summary
    db.topics.save(e)
  })
```

### Update comments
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