just a mongo db note

## **add doc**
- db.<collection>.insertOne(...)
- db.<collection>.insertMany(...)
- by for loop:
for(var i=0; i< 5; i++) {
db.<collection>.insertOne(...)
}

for(var i=0; i< 5; i++) {
db.alpha.insertOne({a: 'a'+i, b: 'b' + i, c: 'c' + 1})
}

## **delete**

- db.<collection>.deleteOne(...)
- db.<collection>.deleteMany(...)

## some operators
### $all
`{<field>: {$all: [<val1>, ....]}}`
---> equivalent to **$and operator** of the specifield values
`{$and: [{<field>: <val1>}, {<field>: <val2>}, ....] }`
### $addToSet
---> returns an array of all unique values
`{$addToSet: <expression>}`

## **Collection**
### capped collection
=> Capped collections are fixed-size collections that support high-throughput operations that insert and retrieve documents based on insertion order. 
=> Capped collections work in a way similar to circular buffers: once a collection fills its allocated space, it makes room for new documents by overwriting the oldest documents in the collection.
1. If an update or a replacement operation changes the document size, the operation will fail.
2. You cannot delete documents from a capped collection.
To remove all documents from a collection, use the drop() method to drop the collection and recreate the capped collection.
3. You cannot shard a capped collection.
4. The aggregation pipeline stage $out cannot write results to a capped collection.
5. check if a collection is capped
db.collection.isCapped()
 
## **ObjectId**
==> 12 bytes in length
1. 4-byte timestamp value
---> ObjectId's creation, measured in seconds since the Unix epoch
2. 5-byte random value generated once per process
---> unique value to the machine process
3. 3-byte incrementing counter
---> initialized to a random value 
