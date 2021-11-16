**it's just a mongo db note.**
* you can find all doc here [https://docs.mongodb.com/manual/reference/](https://docs.mongodb.com/manual/reference/)

## **add doc**

* `db.<collection>.insertOne(...)`
* `db.<collection>.insertMany(...)`
*  by for loop:
`for(var i=0; i< 5; i++) {`
`db.<collection>.insertOne(...)`
`}`

`for(var i=0; i< 5; i++) {`
`db.alpha.insertOne({a: 'a'+i, b: 'b' + i, c: 'c' + 1})`
`}`

## **delete**

- `db.<collection>.deleteOne(...)`
- `db.<collection>.deleteMany(...)`

## some operators
### $all
`{<field>: {$all: [<val1>, ....]}}`
---> equivalent to **$and operator** of the specifield values
`{$and: [{<field>: <val1>}, {<field>: <val2>}, ....] }`
### $addToSet
---> returns an array of all unique values.
---> If the value of the expression is an array, $addToSet appends the whole array as a single element
`{$addToSet: <expression>}`
 => `{<field1>: {$addToSet: "$fieldName"}} as $fieldName is the value`
### $pull
---> removes from an existing array all instances of a value or values that match a specified condition
* `{ $pull: { <field1>: <value|condition>, <field2>: <value|condition>}}`
* ex: `db.stores.update(`
    `{ },`
    `{ $pull: { fruits: { $in: [ "apples", "oranges" ] }, vegetables: "carrots" } },`
    `{ multi: true }`
`)`
### $push
---> append specified value to an array
* `{ $push : { <field1>: <value>, <field2> : <value>, .... } }`
* `db.<collection>.update(`
   `{ _id: 0 },`
   `{ $push: { <field>: <value> } }`
`)`
* `db.<collection>.update(`
   `{ _id: 0 },`
   `{ $push: { <field>: { $each: [ <value>, <value> ] } } }`
`)`

### $each
---> available for use with the $addToSet and $push
* `{ $addToSet: { <field>: { $each: [ <value1>, <value2> ... ] } } }`
* `{ $push: { <field>: { $each: [ <value1>, <value2> ... ] } } }`
### $in
`{ field: { $in: [<value1>, <value2>, ... <valueN> ] } }`
* $or can be used also but if it's the same field so $in is good
* `{ $or: [ { <expression1> }, { <expression2> }, ... , { <expressionN> } ] }`

## **Db and Collections**
### Views
* ==> queryable object whose contents are defined by an aggregation pipeline on other collections or views.
* ==> MongoDB does not persist the view contents to disk. A view's content is computed on-demand when a client queries the view
* `db.createCollection(`
  `"<viewName>",`
  `{`
    `"viewOn" : "<source>",`
    `"pipeline" : [<pipeline>],`
    `"collation" : { <collation> }`
  `}`
`)`
or
`db.createView(`
  `"<viewName>",`
  `"<source>",`
  `[<pipeline>],`
  `{`
    `"collation" : { <collation> }`
  `}`
`)`

### capped collection
* ==> Capped collections are fixed-size collections that support high-throughput operations that insert and retrieve documents based on insertion order. 
* => Capped collections work in a way similar to circular buffers: once a collection fills its allocated space, it makes room for new documents by overwriting the oldest documents in the collection.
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
