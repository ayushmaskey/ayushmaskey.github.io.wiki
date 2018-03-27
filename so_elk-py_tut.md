# [elasticsearch-py](https://elasticsearch-py.readthedocs.io/en/latest/)



* create client connection: 
```python

es = Elasticsearch(['http://localhost:9200/'], verify_certs=True)
if not es.ping():
   raise ValueError("Connection failed")

```



[qbox - python script than interact with es](https://qbox.io/blog/python-scripts-interact-elasticsearch-examples)
* copy request from kibana
