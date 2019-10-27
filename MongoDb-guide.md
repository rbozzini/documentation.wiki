# Note per l'installazione

## Basics

Creare cartella per il db:

    sudo mkdir -p /data/db

Dare diritti completi alla cartella `db`:

    cd /data
    chmod a+rwx

Avvio server locale su localhost:27017

    cd <mongo-root>/bin
    ./mongod

Apertura shell mongo client:

    cd <mongo-root>/bin
    ./mongo

Nota: macOS Catalina non consente di utilizzare la cartella /data/db. Ho spostato la cartella nella home. Per avviare il server:

    mongod  --dbpath /Users/rossellabozzini/data/db

# Ricerche con la mongo shell

## Ricerche array

    db.movieDetails.find({"writers":["Ethan Coen","Joel Coen"]})

Ricerca esatta di documenti in cui l’array writers contiene esattamente quei due valori in quell’ordine.

    db.movieDetails.find({"writers":"Ethan Coen"})

Match con tutti i documenti in cui l’array writers contiene "Ethan Coen", in qualunque posizione e affiancato anche ad altri valori.

    db.movieDetails.find({"writers.0":"Ethan Coen"})

Match con tutti i documenti in cui l’array writers contiene "Ethan Coen" come primo elemento dell’array. 

## Projection

    db.movieDetails.find({"genres.1":"Western"}, {title:1})

Filtra i campi  presentati nel result set.

_id è sempre incluso nei result set. Per escluderlo esplicitamente:

     db.movieDetails.find({"genres.1":"Western"}, {title:1, _id:0})

## Ricerca - Operatori di confronto

    db.movieDetails.find({"runtime" : {$gt:90})

Trova tutti i documenti che hanno il campo `runtime` maggiore di 90 (minuti).

    db.movieDetails.find({"runtime" : {$gte:90, $lte:120}}

Trova tutti i documenti che hanno il campo `runtime` maggiore/uguale di 90 (minuti) e minore/uguale.

    db.movieDetails.find({"runtime" : {$gte:180}, "tomato.meter" : {$gte : 95}}

Trova tutti i documenti che hanno il campo `runtime` maggiore/uguale di 180 (minuti) e `tomato.meter` maggiore/uguale a 95.

    db.movieDetails.find({rated : {$ne : "UNRATED"}})

Trova tutti i documenti che hanno il campo `rate` diverso da `UNRATED`.

    db.movieDetails.find({rated : {$in : ["G", "PG"]}}

Trova tutti i documenti che hanno il campo `rate` che vale o `G` o `PG`.

Using the `$in` operator, filter the `video.movieDetails` collection to determine how many movies list "Ethan Coen" or "Joel Coen" among their writers. Your filter should match all movies that list one of the Coen brothers as writers regardless of how many other writers are also listed. 

    db.movieDetails.find({writers : {$in : ["Ethan Coen", "Joel Coen"]}}, {title:1, writers:1})

## Ricerca - Operatori Element: $exists e $type

[Exists mongo docs](https://docs.mongodb.com/manual/reference/operator/query/exists/#op._S_exists)

    db.records.find( { a: { $exists: true } } )

Ritorna tutti i documenti che contengono un campo di nome 'a', inclusi quelli in cui 'a' vale `null`.

[Type mongo docs](https://docs.mongodb.com/manual/reference/operator/query/type/#document-querying-by-data-type)

    db.addressBook.find( { "zipCode" : { $type : 2 } } );
    db.addressBook.find( { "zipCode" : { $type : "string" } } );

Ritorna tutti i documenti per i quali il campo 'zipCode' è di tipo stringa.

## Ricerca - Operatori logici

[Operatori logici](https://docs.mongodb.com/manual/reference/operator/query-logical/)

    db.inventory.find( { $or: [ { quantity: { $lt: 20 } }, { price: 10 } ] } )

Le opzioni sono inserite in un array. Questo tipo di ricerche necessita di indici per essere performanti. Se non sono definiti degli indici, viene effettuato lo scan dell'intera collection. 

Per definire gli indici:

    db.inventory.createIndex( { quantity: 1 } )
    db.inventory.createIndex( { price: 1 } )

La seguente espressione:

    db.inventory.find( { $and : [ { sale : true }, { qty : { $lt : 20 } } ] })

è equivalente a:

    db.inventory.find( { sale : true }, { qty : { $lt : 20 } } )

L'operatore $and ha senso quando vogliamo specificare più condizioni sullo stesso campo (il JSON non consente di avere due volte lo stesso campo):

    db.inventory.find( { $and: [ { price: { $ne: 1.99 } }, { price: { $exists: true } } ] } )

## Ricerche - Array Query Operators

    db.movieDetails.find({genres: {$all: ["Comedy", "Crime", "Drama"]}}

Ritorna tutti i documenti il cui campo array genres contiene tutti e tre i valori "Comedy", "Crime", "Drama". Può contenerne altri, ma questi devo essere tutti presente, in un ordine qualunque.

    db.movieDetails.find({countries: {$size: 1}})

Ritorna tutti i documenti il cui campo array countries ha dimensione 1.

Operatore `$elemMatch`. Dato il seguente campo array:

```
boxOffice: [ { "country": "USA", "revenue": 228.4 },
             { "country": "Australia", "revenue": 19.6 },
             { "country": "UK", "revenue": 33.9 },
             { "country": "Germany", "revenue": 16.2 },
             { "country": "France", "revenue": 19.8 } ]
```

La query:

    db.movieDetails.find({"boxOffice.country": "Germany", "boxOffice.revenue": {$gt: 17}})

rende il documento perché esiste un elemento nell'array con valore "country": "Germany":

    { "country": "Germany", "revenue": 16.2 }

e elementi con valore "boxOffice.revenue": {$gt: 17}:

    { "country": "USA", "revenue": 228.4 }
    { "country": "Australia", "revenue": 19.6 }
    { "country": "UK", "revenue": 33.9 }
    { "country": "France", "revenue": 19.8 }
    
Ma se volessimo trovare tutti i documenti che contengono in boxOffice un elemento che soddisfa entrambe le condizioni dovremmo utilizzare l'operatore $elemMatch:

    db.movieDetails.find({boxOffice: {$elemMatch: {"country": "Germany", "revenue": {$gt: 17}}}})

In questo caso la query quindi non tornerebbe alcun valore perché l'unico documento che contiene il campo boxOffice non soddisfa il criterio di ricerca. Se invece scrivessimo:

    db.movieDetails.find({boxOffice: {$elemMatch: {"country": "Germany", "revenue": {$gt: 16}}}})

tornerebbe il nostro documento.

## Ricerche testuali

    db.movieDetails.find({"awards.text": {$regex: /^Won .* /}}

Ritorna tutti i documenti il cui campo "awards.text" inizia con la stringa "Won ".

# Object-Document Mapper (ODM)

Il driver mongo mette a disposizione strumenti utili a mappare i Bson in classi java (pojo) e viceversa. 

## Codec registry

Codec registry è una factory di Codec. I Codec sono astrazione che sanno come convertire un BSON in un tipo di dato. I Codec possono essere default o custom. `PojoCodecProvider` consente di registrare i pojo. 

Istanziamo un CodecRegistry utilizzando il default pojo provider e utilizziamolo per definire un pojo che mappi la collection `actors` nella classe `ActorBasic`:

```java
CodecRegistry pojoCodecRegistry =
    fromRegistries(
        MongoClientSettings.getDefaultCodecRegistry(),
        fromProviders(PojoCodecProvider.builder().automatic(true).build()));

MongoCollection<ActorBasic> actors =
    testDb.getCollection("actors", ActorBasic.class).withCodecRegistry(pojoCodecRegistry);
```

Creiamo una query per ricercare un attore dato il suo id:

```java
Bson queryFilter = new Document("_id", actor1Id);

// use our query to pipe our document into an ActorBasic object in one
// quick line
ActorBasic pojoActor = actors.find(queryFilter).iterator().tryNext();
```



# Aggregation framework

## Aggregation

Media di imdv di tutti i film usciti nel 1991. Pipeline:

```
[{$match: {
  year : 1991
}}, {$project: {
  _id : 0, title : 1, "imdb.rating" : 1
}}, {$group: {
  _id: -1,
  avg_rating: {
    "$avg" : "$imdb.rating" 
  }
}}]
```

Traduzione in Java:

```
Arrays.asList(
    match(eq("year", 1991L)), 
    project(fields(excludeId(), 
    include("title", "imdb.rating"))), 
    group(-1L, avg("avg_rating", "$imdb.rating")))
```

## Aggregation Builder

Pipeline con un solo stage. Tutti i film portoghesi:

```java
String country = "Portugal";

// express the match criteria
Bson countryPT = Filters.eq("countries", country);

List<Bson> pipeline = new ArrayList<>();
Bson matchStage = Aggregates.match(countryPT);

// add the matchStage to the pipeline
pipeline.add(matchStage);

AggregateIterable<Document> iterable = moviesCollection.aggregate(pipeline);

// collect all movies into an array list
List<Document> builderMatchStageResults = new ArrayList<>();
iterable.into(builderMatchStageResults);
```
Per ogni film prodotto in Portogallo, quante volte un membro del cast ha partecipato ad un film in Portogallo. In mongo shell:

```
 db.movies.aggregate([
   {$match: {countries: "Portugal"}},
   {$unwind: "$cast"},
   {$group: {_id: "$cast", gigs: {$sum: 1}}}
])
```
In Java:

```java
List<Bson> pipeline = new ArrayList<>();

/*
- $match to find all movies produced in portugal
*/
String country = "Portugal";
Bson countryPT = Filters.eq("countries", country);
Bson matchStage = Aggregates.match(countryPT);

/*
- $unwind the elements of the $cast array
*/
Bson unwindCastStage = Aggregates.unwind("$cast");

/*
- $group based on cast name and count the number of times a cast
member appears in the result set
*/
// group by cast members
String groupIdCast = "$cast";

// use $sum accumulator to sum 1 for each cast member appearance.
BsonField sum1 = Accumulators.sum("count", 1);

// adding both group _id and accumulators
Bson groupStage = Aggregates.group(groupIdCast, sum1);

/*
- $sort based on the new computed field `gigs`
*/

// create the sort order using Sorts builder
Bson sortOrder = Sorts.descending("count");
// pass the sort order to the sort stage builder
Bson sortStage = Aggregates.sort(sortOrder);

/*
With all these stages, we are now ready to call our aggregate method
with a bit more complex of a pipeline than a single $match stage.
*/
pipeline.add(matchStage);
pipeline.add(unwindCastStage);
pipeline.add(groupStage);
pipeline.add(sortStage);

AggregateIterable<Document> iterable = moviesCollection.aggregate(pipeline);

List<Document> groupByResults = new ArrayList<>();
for (Document doc : iterable) {
    System.out.println(doc);
    groupByResults.add(doc);
}
```

L'aggregation framework mette a disposizione stage che combinano altri stage. Un esempio è `$sortByCount` che combina $group, $sum e $sort:

```java
List<Bson> shorterPipeline = new ArrayList<>();

// we already have built booth $match and $unwind stages
shorterPipeline.add(matchStage);
shorterPipeline.add(unwindCastStage);

// create the $sortByCountStage
Bson sortByCount = Aggregates.sortByCount("$cast");

// append $sortByCount stage to shortPipeline
shorterPipeline.add(sortByCount);

// list to collect shorterPipeline results
List<Document> sortByCountResults = new ArrayList<>();

for (Document doc : moviesCollection.aggregate(shorterPipeline)) {
    System.out.println(doc);
    sortByCountResults.add(doc);
}
```


TODO
* /mflix/src/test/java/mflix/lessons/UsingAggregationBuilders.java
* /mflix/src/test/java/mflix/lessons/BasicReads.java
* /mflix/src/test/java/mflix/lessons/BasicWrites.java
* /mflix/src/test/java/mflix/lessons/CursorMethodsAndAggEquivalents.java
* /mflix/src/test/java/mflix/lessons/UpdateOperators.java
* $lookup (compass aggregation)

Esempio lookup:

```
[{$match: {
  year : {'$gte' :1980, '$lt' : 1990}
}}, {$lookup: {
  from: 'comments',
  let: { 'id' : '$_id'},
  pipeline: [
    {'$match':
       {'$expr' : {'$eq': [ '$movie_id', '$$id']}}
    },
    {
      '$count' : 'count'
    } 
  ],
  as: 'movie_comments'
}}]
```

```java

```

# Data Modeling Pattern

## Attribute pattern

Collection contenente documenti che presentano dati specifici che possono variare da documento a documento. Per riuscire ad avere Query performanti, è necessario raggruppare questi attributi in un array contenente coppie chiave-valore. Ad esempio il seguente documento:

```
{
  "_id": ObjectId("5c5348f5be09bedd4f196f18"),
  "title": "Cookies in the sky",
  "artist": "Michelle Vinci",
  "date_acquisition": ISODate("2017-12-25T00:00:00.000Z"),
  "location": "Blue Room, 20A",
  "on_display": false,
  "in_house": false,
  "events": [{
    "moma": ISODate("2019-01-31T00:00:00.000Z"),
    "louvres": ISODate("2020-01-01T00:00:00.000Z")
  }]
}
```

andrà modellato come segue:

```
{
  "_id": ObjectId("5c5348f5be09bedd4f196f18"),
  "title": "Cookies in the sky",
  "artist": "Michelle Vinci",
  "date_acquisition": ISODate("2017-12-25T00:00:00.000Z"),
  "location": "Blue Room, 20A",
  "on_display": false,
  "in_house": false,
  "events": [
    {"k":"moma", "v":ISODate("2019-01-31T00:00:00.000Z")},
    {"k":"louvres", "v":ISODate("2020-01-01T00:00:00.000Z")}
  ]
}
```

A questo punto si può definire un indice come segue:

```
db.items.createIndex({"events.k":1, "events.v":1})
```

E sarà possibile ricercare in modo efficiente:

```
db.items.find({"events":{"$elemMatch":{"k":"moma", "v":ISODate("2019-01-31T00:00:00.000Z")}}})
```

## Extended Reference Pattern

Tipico approccio nelle One To Many reletionship. L'obiettivo è limitare il più possibile l'accesso più Collection (join). Per fare ciò riportiamo nella Collection del lato 'many' le info relative l'altra Collection maggiormente riferite (e che sono tendenzialmente informazioni statiche).

Ad esempio abbiamo le due Collection:

Orders:

```
{
    order_id : ObjectId("5c5348f5be09bedd4f196f18"),
    customer_id : ObjectId("5c5348f5be09bedd4f196f19")
}
```

Customers

```
{
    customer_id : ObjectId("5c5348f5be09bedd4f196f19"),
    street : "...",
    city : "...",
    country : "...",
    since : "...",
    is_premium : "...",
}
```

Può essere utile inserire le informazioni relative l'indirizzo di spedizione all'interno dell'ordine:

```
{
    order_id : ObjectId("5c5348f5be09bedd4f196f18"),
    customer_id : ObjectId("5c5348f5be09bedd4f196f19"),
    shipping_address : {
        street : "...",
        city : "...",
        country : "..."
    }
}
```

Il dato è duplicato, ma si tratta di un dato che cambia raramente e questa modellazione consente di evitare l'accesso alla Collection customers nelle fasi di lavorazione dell'ordine.

## Subset Pattern

Consente di evitare che i documenti crescano a dismisura creando problemi di memoria. Consiste nel suddividere i dati potenzialmente consistenti in un documento collegato in una Collection extra info. E' anche possibile mantenere nella Collection principale solo una parte delle informazioni (ad esempio le più importanti/recenti) e spostare il resto in unìaltra collettion.

Ad esempio consideriamo la Collection Movies. Il campo complete_script può essere inserito in una Collection apposita movies_extra_info. Se il cast è corposo, manteniamo solo gli attori principali nel documenti in movies e spostiamo gli altri in una Collection cast.

## Computed Pattern

I documenti contengono al loro interno campi calcolati in fase di update rendendo così le letture più veloci.

## Bucket Pattern

Caso d'uso: big data, dati da sensori. Per evitare la presenza di troppi documenti o documenti troppo grandi, organizzo i documenti secondo un timing, ad esempio uno all'ora, o uno al giorno. Conterrà solo le rilevazioni del range temporale di riferimento.

## Tree Pattern

Per descrivere una struttura gerarchica.

### Parent References

```
{
  name: "Office",
  parent: "Swang"
}
```

```
{
  "_id": "<objectId>",
  "name": "<string>",
  "role": "<string>",
  "department": {
    "name": "<string>",
    "id": "<objectId>"
  },
  "reports_to": {
    "id": "<objectId>",
    "name": "<string>"
  }
}
```

NO - All ancestors of X (tutta la gerarchia).  
OK - Children of Y.  
NO - Children of Z (tutta la gerarchia).  
OK - Modificare tutti quelli che rispondono a N in modo che rispondano a P.    

### Child References

```
{
  name: "Office",
  children: ["Books", "Electronics", "Stickers"]
}
```

```
{
  "_id": "<objectId>",
  "name": "<string>",
  "role": "<string>",
  "department": {
    "name": "<string>",
    "id": "<objectId>"
  },
  "reports": [
    { "id": "<objectId>", "name": "<string>" }
  ]
}
```

NO - All ancestors of X (tutta la gerarchia).  
NO - Children of Y.  
OK - Children of Z (tutta la gerarchia).  
NO - Modificare tutti quelli che rispondono a N in modo che rispondano a P.  


### Array of Ancestors

```
{
  name: "Books",
  ancestors: ["Swang", "Office"]
}
```


```
{
  "_id": "<objectId>",
  "name": "<string>",
  "role": "<string>",
  "department": {
    "name": "<string>",
    "id": "<objectId>"
  },
  "reports_to": [
    { "id": "<objectId>", "name": "<string>" }
  ]
}
```

OK - All ancestors of X (tutta la gerarchia).  
OK - Children of Y.  
OK - Children of Z (tutta la gerarchia).  
NO - Modificare tutti quelli che rispondono a N in modo che rispondano a P.  

### Materialized Paths

Ricerche con regular expresiones.

{
  name: "Books",
  ancestors: ".Swang.Office"
}

```
{
  "_id": "<objectId>",
  "name": "<string>",
  "role": "<string>",
  "department": {
    "name": "<string>",
    "id": "<objectId>"
  },
  "reports_to": "<string>/<string>/<string>"
}
```

OK - All ancestors of X (tutta la gerarchia).  
NO - Children of Y.  
NO - Children of Z (tutta la gerarchia).  
NO - Modificare tutti quelli che rispondono a N in modo che rispondano a P.  

### Ancestor Array + Parent Reference

Approccio misto

```
{
  name: "Umbrellas",
  parent: "Fashion",
  ancestors: ["Swang","Fashion"]
}
```