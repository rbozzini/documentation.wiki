* [Setup VB Ubuntu Server](#Setup-VB-Ubuntu-Server)
* [Installazione Elasticsearch e Kibana in VB Ubuntu Server](#Installazione-Elasticsearch-e-Kibana-in-VB-Ubuntu-Server)
* [Elasticsearch REST api examples](#Elasticsearch-REST-api-examples)
* [Shards](#shards)
    * [Replica shards](#replica-shards)
* [Mapping](#Mapping)
* [Search](#Search)
* [Json Bulk import](#Json-Bulk-import)
* [Update documents](#Update-documents)
* [Delete](#Delete)
* [Concurrency](#Concurrency)
* [Query Lite](#Query-Lite)

## Setup VB Ubuntu Server

Download iso [Ubuntu Server](https://ubuntu.com/#download).

[Istruzioni](https://askubuntu.com/questions/775762/how-do-you-copy-paste-between-mac-osx-and-ubuntuserver-14-04-inside-virtualbox) per aprire una porta ssh in VB.

Start Ubuntu Server:

```
vboxmanage startvm "Ubuntu Server" --type headless
```

Connect ssh:

```
ssh -l rossella 127.0.0.1 -p 2222
```

Logout e uscita da ssh:

```
logout
vboxmanage controlvm "Ubuntu Server" poweroff
```

Alias comodi:

```
alias startubuntu='/Users/rossellabozzini/Corsi/UdemyElasticsearch/start-ubuntu-server.sh'
alias stopubuntu='vboxmanage controlvm "Ubuntu Server" poweroff'
```

## Installazione Elasticsearch e Kibana in VB Ubuntu Server

[Istruzioni](https://sundog-education.com/elasticsearch/) per installare Elasticsearch e Kibana in Ubuntu Server.

Cartella di installazione di Elasticsearch: `/etc/elasticsearch`

Start Elasticsearch:

```
sudo /bin/systemctl daemon-reload
sudo /bin/systemctl enable elasticsearch.service
sudo /bin/systemctl start elasticsearch.service
```

Check if Elasticsearch is up and running:

```
curl -XGET 127.0.0.1:9200
```

## Elasticsearch REST api examples

Query:

```
curl -H 'Content-Type: application/json' -XGET '127.0.0.1:9200/shakespeare/_search?pretty' -d 
'
{
    "query" : {
        "match_phrase" : {
        "text_entry" : "to be or not to be"}
    }
}
'
```

Response:

```
{
  "took" : 2564,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 1,
      "relation" : "eq"
    },
    "max_score" : 13.889601,
    "hits" : [
      {
        "_index" : "shakespeare",
        "_type" : "_doc",
        "_id" : "34229",
        "_score" : 13.889601,
        "_source" : {
          "type" : "line",
          "line_id" : 34230,
          "play_name" : "Hamlet",
          "speech_number" : 19,
          "line_number" : "3.1.64",
          "speaker" : "HAMLET",
          "text_entry" : "To be, or not to be: that is the question:"
        }
      }
    ]
  }
}
```

Insert:

```
curl -H 'Content-Type: application/json' -XPUT 127.0.0.1:9200/movies/movie/109487 -d '
{
    "genre" : ["IMAX","Sci-Fi"],
    "title" : "Interstellar",
    "year" : 2014
}
'
```

Response:

```
{
    "_index":"movies",
    "_type":"movie",
    "_id":"109487",
    "_version":1,
    "result":"created",
    "_shards":{
        "total":2,
        "successful":1,
        "failed":0
    },
    "_seq_no":0,
    "_primary_term":1
}
```

## Shards

Documents are **hashed** to a particular **shard**. It can hash that to a particular shard I.D.. So we have some mathematical function that can very quickly figure out which shard owns the given document, and it can redirect you to the appropriate shard in your cluster very quickly.

Each shard may be on a **different node in a cluster**.

Every shard is a self contained Lucene index of its own.

### Replica shards

This is how elastic search maintains resiliency to failure.

**Write** requests are routed to the primary shard, then replicated.  
**Read** requests are routed to the primary or any replica.

The number of primary shards cannot be changed later.

```
PUT /testindex
{ 
    "settings" : {
        "number_of_shards" : 3,
        "number_of_replicas" : 1
    }
}
```

In this example, we're saying we want **three primary shards** and **one replica** > total = 6 shards,  three primary shards and one replica of each of those primary shards.

Example: an index configured with 5 primary shards anche 3 replicas has 20 shards in total: 5 + 3*5 = 20 

## Mapping

Create/modify mapping:

```
PUT host:port/<index>/movies
Content-Type: application/json

{
    "mappings" : {
        "properties" : {
            "id" : {
                "type" : "integer"
            },
             "year" : {
                "type" : "date"
            },
            "genre" : {
                "type" : "keyword"
            },
            "title" : {
                "type" : "text",
                "analyzer" : "english"
            }
        }
    }
}
```

Then must reindex all data (i.e. bulk import).

Getting current mapping for an index:

```
GET host:port/<index>/_mapping
```

Delete entire index

```
DELETE http://127.0.0.1:9200/movies
```

## Search

Query all:

```
GET host:port/<index>/_search?pretty
```

Response (1 document):

```
{
  "took" : 84,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 1,
      "relation" : "eq"
    },
    "max_score" : 1.0,
    "hits" : [
      {
        "_index" : "movies",
        "_type" : "movie",
        "_id" : "109487",
        "_score" : 1.0,
        "_source" : {
          "genre" : [
            "IMAX",
            "Sci-Fi"
          ],
          "title" : "Interstellar",
          "year" : 2014
        }
      }
    ]
  }
}
```

## Json Bulk import

Json format for each document (two separate lines):

```
{ "create" : { "_index" : "movies", "_id" : "135569" } }
{ "id": "135569", "title" : "Star Trek Beyond", "year":2016 , "genre":["Action", "Adventure", "Sci-Fi"] }
...
```

Bulk import:

```
PUT host:port/_bulk?pretty --data-binary @movies.json
```

## Update documents

In elastic search, documents are immutable, you can't actually change a document once it's been written.

Elastic search automatically maintains an `_version` field on every document that you put into it. So what you can do to update a document is to create a **new copy of that document with an incremented _version number**. All that matters is that the **unique id for the document and its version together are unique**, so you can have multiple versions of a given document and **elsatic search will automatically use the most recent version** that you've created.

So when you do an update request on elastic search, what really happens is a new document, an entirely new document, gets created with an incremented_version number, and then the old document gets marked for deletion. Elastic search will do a cleanup pass later on, whenever it feels the need to do so, and at that point the old version will go away.

Update whole document:

```
PUT host:port/<index>/_doc/<doc_id>?pretty -d '
{
    "id":"109487",
    "genre":["IMAX", "Sci-Fi"],
    "title":"Interstellar",
    "year":2014}' 
}'
```

Update single field:

```
POST host:port/<index>/_doc/<doc_id>/_update -d '
{
    "doc":
        {
            "title":"Interstellar"
        }
}' 
```

## Delete

```
DELETE host:port/<INDEX>/_doc/<ID>
```

## Concurrency

**Optimistic concurrency control**: if you have many web servers or many clients that are trying to talk to elasticsearch at once and trying to update the same document at the same time you can use these sequence numbers in order to ensure that you're not stomping on each other and retry on conflicts and using an explicit sequence number in your updates are ways to work around this issue.

```
"_seq_no" : 12,
"_primary_term" : 2,
```

So the current revision of the Interstellar document is actually **sequence number** 12 and **primary term** 2. This is separate from the version number that we used for updates. So this is something new an elastic search 7 that gives you more finer control over concurrency.

Now we want to update this document but restrict that update to this particular sequence number so that if someone else is trying to do the same thing that won't work to do that.

```
PUT host:port/<index>/_doc/<doc_id>?if_seq_no=12&if_primary_term=2 -d '
{
    "id":"109487",
    "genre":["IMAX", "Sci-Fi"],
    "title":"Interstellar foo",
    "year":2014}' 
}'
```

After update:

```
{
  "_index" : "movies",
  "_type" : "_doc",
  "_id" : "109487",
  "_version" : 11,
  "_seq_no" : 13,
  "_primary_term" : 2,
  "found" : true,
  "_source" : {
    "id" : "109487",
    "genre" : [
      "IMAX",
      "Sci-Fi"
    ],
    "title" : "Interstellar",
    "year" : 2014
  }
}
```

**Retry on conflict parameter**:


```
POST host:port/<index>/_doc/<doc_id>?_update?retry_on_conflict=5 -d '
{    "doc":
        {
            "title":"Interstellar"
        }
}'
```

## Search with Elasticsearch

### Query Lite

```
GET http://127.0.0.1:9200/movies/_search?q=title:star

GET http://127.0.0.1:9200/movies/_search?q=+year>2010+title:trek
```

[URI search documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-uri-request.html)

### Filters and queries

If you have a binary operation, where the answer is basically yes or no, you want to use a filter instead of a query (returning data in terms of relevance ). Filters are much more efficient than queries. Not only are they faster, but the results can be cached by elastic search. So that if you do another query using the same filter they'll get back the results even faster.

Types of filters:

| Type | Descrption | Example |
| --- | --- | --- |
| `term` | filter by exact values | `{"term" : {"year" : 2014}}` |
| `terms` | match if any in a list match | `{"terms" : {"genre" : ["Sci-Fi", "Adventure"]}}` |
| `range` | find numbers or dates in a given range | `{"range" : {"year" : {"gte" : 2010}}` |
| `exists` | find documents where a field exists | `{"exists" : {"field" : "tags"}}` |
| `missing` | find documents where a field is missing | `{"missing" : {"field" : "tags"}}`|
| `bool` | combine filters with Boolean logic (must, must not, should) | |


Types of queries:

| Type | Descrption | Example |
| --- | --- | --- |
| `match_all` | returns all documents and is the default. Normally used with a filter. | `{"match_all" : {}}` |
| `match` | search analyzed results such as full text search | `{"match" : {"title" : "star"}}` |
| `multi_match` | run the same query on multiple fields | `{"multi_match" : {"query" : "star", "fields" : ["title", "synopsis"]}}` |
| `bool` | works like a bool filter, but results are scored by relevance |  |

Syntax queries are wrapped in a query block, filters are wrapped in a filter block, and you can combine filters inside queries, and queries inside a filter. Filters can combine to do more complex things:

```
GET host:port/movies/_search

{
    "query" : {
        "bool" : {
            "must" : {"term" : {"title" : "trek"}},
            "filter" : {"range" : {"year" : {"gte" : 2010}}}
        } 
    }
}
```

Some examples:

```
{
    "query" : {
        "bool" : {
            "must" : {"term" : {"title" : "trek"}},
            "filter" : {"range" : {"year" : {"gte" : 2010}}}
        } 
    }
}

{
    "query" : {
        "bool" : {
            "must" : {"match_phrase" : {"title" : "Star Trek"}},
            "filter" : {"range" : {"year" : {"gte" : 1980}}}
        }
    }
}

```

Parameter slop > max distance between words:

```
{
    "query" : {
        "match_phrase" : {
            "title" : {
                "query" : "star beyond",
                "slop" : 1
            }
        } 
    }
}
``` 

## Pagination

``` 
GET http://127.0.0.1:9200/movies/_search?size=2&from=2&pretty
``` 

````
GET http://127.0.0.1:9200/movies/_search
Content-Type: application/json

{
    "from" : 2,
    "size" : 2,
    "query" : {
        "match" : {
            "genre" : "Sci-Fi"
        } 
    }
}
````

## Sort

``` 
GET http://127.0.0.1:9200/movies/_search?sort=year&pretty
``` 

If you have a text field like the title in our movie dataset, those are going to be analyzed for full text search, so that you can do partial matches and get back fuzzy queries and things like that.

You can't use that for sorting documents, because the inverted index just contains the individual terms of that title. We can do partial matching but the actual entire string as a whole is not being stored.


So if you know that you need to do full text search on a field, but you also want to sort of the entirety 
of that field as well. You can keep two copies of it:

``` 
{
    "mappings" : {
        "properties" : {
            "title" : {
                "type" : "text",
                "fields" : {
                    "raw" : {
                        "type" = keyword
                    }
                }
            }
        }
    }
}
``` 

So it is analyzed for **full text search**, but we're also creating a field within that called **raw**, and that is being analyzed as a keyword. Which as you may recall is not analyzed, that just stores a straight up copy of the title in the raw field.

So what we end up creating here is both the title field that can be used for full text search, and also a `title.raw` field that you can **use for sorting purposes** or any other purpose that may require an on analyzed field.

``` 
GET http://127.0.0.1:9200/movies/_search?sort=title.raw&pretty
``` 