# [elasticsearch-py](https://elasticsearch-py.readthedocs.io/en/latest/)



* create client connection: 
```python

es = Elasticsearch(['http://localhost:9200/'], verify_certs=True)
if not es.ping():
   raise ValueError("Connection failed")

```



[qbox - python script than interact with es](https://qbox.io/blog/python-scripts-interact-elasticsearch-examples)
* copy request from kibana
* modify time range - absolute (jan1 - jan 15) or relative (now to now-24H)
* make sure kibana request is valid JSON [sence](https://www.elastic.co/guide/en/sense/current/installing.html)

[tryolabs python + elastic first step](https://tryolabs.com/blog/2015/02/17/python-elasticsearch-first-steps/)


[bitquabit: having fun with py es I](https://bitquabit.com/post/having-fun-python-and-elasticsearch-part-1/)
