# MongoDB Shell (mongosh) Cheat Sheet

## Conexión

```js
mongosh                                              // local por defecto (localhost:27017)
mongosh "mongodb://admin:admin123@localhost:27017"   // con credenciales
mongosh --host localhost --port 27017 -u admin -p     // pide password
mongosh "mongodb://user:pass@host:27017/db?authSource=admin"

// Dentro del shell
use admin
db.auth("admin", "admin123")
```

## Bases de datos

```js
show dbs                      // listar bases de datos
show databases                // idem
use mydb                      // crear / cambiar de base
db                            // base actual
db.getName()                  // nombre de la base actual
db.dropDatabase()             // borrar la base actual
db.stats()                    // estadísticas
```

## Colecciones

```js
show collections              // listar colecciones
db.createCollection("users")
db.createCollection("logs", { capped: true, size: 1048576 })
db.users.drop()               // borrar colección
db.users.renameCollection("clientes")
db.getCollectionNames().forEach(print)
db.users.stats()
```

## CRUD — Create

```js
db.users.insertOne({ name: "Ana", age: 30 })
db.users.insertMany([{ name: "Luis" }, { name: "Eva" }])
db.users.insert({ name: "Old" })            // legacy, sigue funcionando
```

## CRUD — Read

```js
db.users.find()                              // todos
db.users.find().pretty()                     // formato legible
db.users.find({ age: 30 })                   // filtro igualdad
db.users.findOne({ name: "Ana" })            // primer resultado
db.users.find({ age: { $gt: 18 } })          // mayor que
db.users.find({ age: { $gte: 18, $lt: 65 } })
db.users.find({ name: { $in: ["Ana", "Eva"] } })
db.users.find({ name: /^A/ })                // regex
db.users.find({}, { name: 1, _id: 0 })       // proyección (solo name)
db.users.find().sort({ age: -1 })            // orden desc
db.users.find().limit(10).skip(20)           // paginación
db.users.countDocuments({ age: { $gt: 18 } })// contar
db.users.distinct("age")                     // valores únicos
db.users.find().explain("executionStats")    // plan de ejecución
```

### Operadores de consulta

```js
$eq  $ne  $gt  $gte  $lt  $lte  $in  $nin  $exists  $regex  $size  $type
$and  $or  $not  $nor
$elemMatch          // arrays de documentos
```

```js
db.users.find({ $or: [{ age: { $lt: 18 } }, { age: { $gt: 65 } }] })
db.users.find({ tags: { $elemMatch: { name: "x", score: { $gt: 5 } } } })
db.users.find({ email: { $exists: true } })
```

## CRUD — Update

```js
db.users.updateOne({ name: "Ana" }, { $set: { age: 31 } })
db.users.updateMany({ active: false }, { $set: { active: true } })
db.users.updateOne({ name: "Ana" }, { $inc: { age: 1 } })
db.users.updateOne({ name: "Ana" }, { $push: { tags: "vip" } })
db.users.updateOne({ name: "Ana" }, { $addToSet: { tags: "vip" } })   // sin duplicados
db.users.updateOne({ name: "Ana" }, { $pull: { tags: "old" } })
db.users.updateOne({ name: "Ana" }, { $unset: { temp: "" } })
db.users.updateOne({ name: "Ana" }, { $rename: { age: "edad" } })
db.users.replaceOne({ name: "Ana" }, { name: "Ana", edad: 31 })
db.users.findOneAndUpdate({ name: "Ana" }, { $set: { age: 32 } }, { returnDocument: "after" })
```

### Operadores de update

```js
$set  $unset  $inc  $mul  $min  $max  $rename  $currentDate
$push  $pop  $pull  $pullAll  $addToSet
$setOnInsert
```

## CRUD — Delete

```js
db.users.deleteOne({ name: "Ana" })
db.users.deleteMany({ active: false })
db.users.deleteMany({})                  // borrar TODOS los documentos
db.users.findOneAndDelete({ name: "Ana" })
```

## Índices

```js
db.users.createIndex({ email: 1 })                    // ascendente
db.users.createIndex({ email: 1 }, { unique: true })
db.users.createIndex({ name: "text" })                // texto
db.users.createIndex({ location: "2dsphere" })        // geoespacial
db.users.createIndex({ email: 1 }, { expireAfterSeconds: 3600 }) // TTL
db.users.getIndexes()
db.users.dropIndex("email_1")
db.users.dropIndexes()
db.users.find({ email: "x" }).explain("executionStats")
```

## Agregación (Aggregation Pipeline)

```js
db.sales.aggregate([
  { $match: { status: "paid" } },
  { $group: { _id: "$customer", total: { $sum: "$amount" } } },
  { $sort: { total: -1 } },
  { $limit: 5 }
])
```

### Etapas comunes

```js
$match  $project  $group  $sort  $limit  $skip  $unwind
$lookup  $addFields  $set  $unset  $count  $facet  $replaceRoot
```

### Acumuladores

```js
$sum  $avg  $min  $max  $first  $last  $push  $addToSet  $count
```

### $lookup (join)

```js
db.orders.aggregate([
  { $lookup: {
      from: "users",
      localField: "userId",
      foreignField: "_id",
      as: "user"
  } },
  { $unwind: "$user" }
])
```

## Roles y usuarios

```js
db.createUser({
  user: "appuser",
  pwd: "secret",
  roles: [{ role: "readWrite", db: "mydb" }]
})
db.getUsers()
db.dropUser("appuser")
db.updateUser("appuser", { pwd: "nuevo" })
db.changeUserPassword("appuser", "nuevo")
show roles
db.grantRolesToUser("appuser", [{ role: "dbAdmin", db: "mydb" }])
```

## Utilidades del shell

```js
help                          // ayuda general
db.help()                     // ayuda de métodos de db
db.users.help()               // ayuda de métodos de colección
show profile                  // nivel de profiling
db.setProfilingLevel(1)
db.getProfilingStatus()

// Import/export (desde la terminal, no dentro del shell)
// mongoexport --uri="..." --collection=users --out=users.json
// mongoimport --uri="..." --collection=users --file=users.json
// mongodump --uri="..." --out=dump/
// mongorestore --uri="..." dump/
```

## Copias de seguridad

```bash
mongodump --uri="mongodb://admin:admin123@localhost:27017" --out=./dump
mongorestore --uri="mongodb://admin:admin123@localhost:27017" ./dump
mongoexport --uri="mongodb://admin:admin123@localhost:27017" --db=test --collection=users --out=users.json
mongoimport --uri="mongodb://admin:admin123@localhost:27017" --db=test --collection=users --file=users.json
```

## Atajos útiles

```js
db.users.find().forEach(printjson)     // imprimir bonito cada doc
db.users.find().toArray()              // convertir cursor a array
Object.keys(db.users.findOne())        // campos del primer documento
db.users.find().count()                // legacy (usar countDocuments)
exit                                   // salir
quit                                   // salir
```
