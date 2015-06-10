## Database scripts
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

db.comments
  .update({ context: 'summary' },
    { $set: { context: 'body' }}, 
    { multi: true })
```