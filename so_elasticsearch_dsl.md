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

```json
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
