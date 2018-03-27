# [rest]

[Python Data Science - marcobonzanini](https://marcobonzanini.com/2015/02/02/how-to-query-elasticsearch-with-python/)

* elastic 
`http://hostname:port/index_name/doc_type/doc_id`

* add document
```python
curl -XPOST http://localhost:9200/test/articles/1 - d '{
   "content": "The quick brown fox"
}'
```

* search for indexed document
```python
curl -XPOST http://localhost:9200/test/articles/_search?pretty=true -d '{
  "query": {
     "match": {
       "content": "dog"
     }
   }
}'
```

* imports `from requests import get, post`

* search for "term" from es located in "uri"
```python
def search(uri, term):
  '''Simple elasticsearch query'''
  query = json.dumps({
    "query": {
	"match": {
	   "content": term
	}
    }
  })

  response = requests.get(uri, data=query)
  results = json.loads(response.text)
  return results
```

* prettify the results 
```python
def format_result(results):
   '''Print results nicely'''
   data = [doc for doc in results['hits']['hits']]
   for doc in data:
   print( "%s) %s" % (doc['_id'], doc['_source']['content']) )
```

* create new document
```python
def create_doc(uri, doc_data={}):
   '''create new doc'''
   query = json.dumps(doc_data)
   response = resquests.post(uri, data=query)
   print(response)
```

