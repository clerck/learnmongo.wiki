Welcome to the learnmongo wiki!

**add doc**
- db.<collection>.insertOne(...)
- db.<collection>.insertMany(...)
- by for loop:
for(var i=0; i< 5; i++) {
db.<collection>.insertOne(...)
}

for(var i=0; i< 5; i++) {
db.alpha.insertOne({a: 'a'+i, b: 'b' + i, c: 'c' + 1})
}
**delete**
- db.<collection>.deleteOne(...)
- db.<collection>.deleteMany(...)