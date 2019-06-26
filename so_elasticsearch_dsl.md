# py elastic

References
 * [Elasticsearch DLS](https://elasticsearch-dsl.readthedocs.io/en/latest/)
 * [Elasticsearch py](https://elasticsearch-py.readthedocs.io/en/master/)
 * [tryolabs](https://tryolabs.com/blog/2015/02/17/python-elasticsearch-first-steps/)
 * [bitquabit](https://bitquabit.com/post/having-fun-python-and-elasticsearch-part-1/)
 * [qbox](https://qbox.io/blog/python-scripts-interact-elasticsearch-examples)
 * [analyticsvidhya](https://www.analyticsvidhya.com/blog/2017/05/beginners-guide-to-data-exploration-using-elastic-search-and-kibana/)
 * [macrobonzanini](https://marcobonzanini.com/2015/02/02/how-to-query-elasticsearch-with-python/)
 * [django debug toolbar](https://github.com/Benoss/django-elasticsearch-debug-toolbar)

Table of content
* [curl](#curl)
* [Search API](#Search_API)
* [Metric Aggregation](#Metric_Aggregtion)
* [Bucket Aggregation](#Bucket_aggregation)
  * [Adjacency Matrix Agg](#Adjacency_matrix)
  * [Children Agg](#Children_matrix)
  * [Composite Agg](#composite_agg)
  * [Date Histogram Agg](#date_histogram_agg)
  * [Date Range Agg](#date_range_agg)

## curl
```bash
# status of elastic
curl -XGET localhost:9200/

# all indices
curl http://localhost:9200/_aliases?pretty=1 

# indices with health and size
curl 'localhost:9200/_cat/indices?v'

```

 




## [Search API]((https://www.tutorialspoint.com/elasticsearch/elasticsearch_basic_concepts.htm))

```bash
POST http://localhost:9200/index1, index2, index3/_search

POST http://localhost:9200/_all/_search

POST http://localhost:9200/school*/_search

POST http://localhost:9200/school*, -school_gov/_search		#all school indices except school_gov

POST http://localhost:9200/school*, book_shops/_search?ignore_inavaiable = true

POST http://localhost:9200/_all/_search?pretty = true		#pretty result

GET http://localhost:9200/_all/_search/1

GET http://localhost:9200/_all/_search/1?fields = name, fees

GET http://localhost:9200/_all/_search/1/_source

DELETE http://localhost:9200/_all/_search/4

GET http://localhost:9200/_all/_search?q = name:central		#with name central

GET http://localhost:9200/_all/_search/
{
 "query":{
  "query_string": {
    "query":"up"
  }
 }
}
```

## [Metric Aggreagtion](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-metrics.html)
```bash
##syntax
"aggregations": {
  "<aggregation_name>": {
    "<aggregation_type>": {
      <aggregation_body>
    }

    [,"meta": { [<meta_data_body>] }]?
    [,"aggregations": { [<sub_aggregation>]+ } ]?
  }
}

##average fee of all schools
POST http://localhost:9200/schools/_search
{
 "aggs":{
   "avg_fees": {"avg": {"field": "fees}}
 }
}

##Cardinality aggregation - distinct school name count
POST http://localhost:9200/schools/_search
{
   "aggs":{
      "distinct_name_count":{"cardinality":{"field":"name"}}
   }
}

##Extended stats aggregation - count, min, max, sum, variance, std_dev etc of numeric field
POST http://localhost:9200/schools/_search
{
   "aggs" : {
      "fees_stats" : { "extended_stats" : { "field" : "fees" } }
   }
}

##Max Aggregation - max fee
POST http://localhost:9200/schools/_search
{
   "aggs" : {
      "max_fees" : { "max" : { "field" : "fees" } }
   }
}
```

##[Bucket Aggregation](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-bucket.html)
>> similar to group by clause

####[Adjacency matrix aggregation](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-bucket-adjacency-matrix-aggregation.html)
>> returns adjacency matrix, new and may changing
>> undirected weighted graph
```bash
GET emails/_search
{
  "size": 0,
  "aggs" : {
    "interactions" : {
      "adjacency_matrix" : {
        "filters" : {
          "grpA" : { "terms" : { "accounts" : ["hillary", "sidney"] }},
          "grpB" : { "terms" : { "accounts" : ["donald", "mitt"] }},
          "grpC" : { "terms" : { "accounts" : ["vladimir", "nigel"] }}
        }
      }
    }
  }
}

```

####[Children Agg](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-bucket-children-aggregation.html)
>> dont understand what its for


####[Composite Agg](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-bucket-composite-aggregation.html)
```bash

```
