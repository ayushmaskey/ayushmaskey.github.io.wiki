## [LOGSTASH](https://github.com/Security-Onion-Solutions/security-onion/wiki/Logstash)

* [logstash plugins](https://github.com/logstash-plugins/logstash-output-elasticsearch)

* [elastic](https://www.elastic.co/products/logstash)
  * server side data processing pipeline
  * ingests data from multitude of sources simultaneously, tranform it and send it to es

**performance**
  * number of parallel workers `/etc/logstash/logstash.yml` --> `pipeline.workers`
  * RAM `/etc/nsm/securityonion.conf` --> `LOGSTASH_HEAP`
    * 25% of RAM but no more than 31GB
    * [more about heap](https://www.elastic.co/guide/en/elasticsearch/guide/current/heap-sizing.html)

**parsing** `/etc/logstash/custom`--> `/etc/logstash/conf.d`

## [Memory](https://www.elastic.co/guide/en/logstash/current/persistent-queues.html)
* logstash uses in-memory bounded queues between pipeline stages (input --> pipeline worker) to buffer events
* in-memory queue is fixed and cannot be changed

**if there is problem with default in-memory queue --> persistent**
`/etc/logstash/logstash.yaml` --> `#queue.type: persisted` --> `#queue.max_bytes: 1gb`

* check dropped events
`/etc/logstash/logstash.yml` --> `dead_letter_queue.enable: true`
* dead letter queue files are located in `/nsm/logstash/dead_letter_queue/main/`

## [Redis](https://github.com/Security-Onion-Solutions/security-onion/wiki/Redis)
* when using storage nodes, logstash on master outputs to Redis on master server
* Redis queues events from logstash output to logstash input on storage node from Redis
* logstash (output in master) --> Redis --> logstash (input in storage)
* if Kibana dont see it check [redis queue](https://github.com/Security-Onion-Solutions/security-onion/wiki/Redis#queue)

## [Data fields](https://github.com/Security-Onion-Solutions/security-onion/wiki/Data-Fields)
* logstash processes bro logs, IDS alerts etc
* formats those data into many different data fields
* uses `/etc/logstash/logstash-template.json` and `/etc/logstash/beats-template.json`

[ElastAlert fields](https://github.com/Security-Onion-Solutions/security-onion/wiki/Elastalert-Fields)

[Alert Data fields](https://github.com/Security-Onion-Solutions/security-onion/wiki/Alert-Data-Fields)

[Bro](https://github.com/Security-Onion-Solutions/security-onion/wiki/Bro-Fields)
