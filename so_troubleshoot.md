

> problem
 * filename: `cat /var/log/logstash/logstash.log`
 * error: `[logstash.outputs.elasticsearch] retrying failed action with response code: 403 ({"type"=>"cluster_block_exception", "reason"=>"blocked by: [FORBIDDEN/12/index read-only / allow delete (api)];"})`
 * issue: no space in server, can;t delete existing index
 * started after update to elastic stack 6.2.2 from 5.6 in security onion
> solution
```bash
curl -XPUT -H "Content-Type: application/json" http://localhost:9200/_all/_settings -d '{
  "index": {
    "blocks.read_only": false,
    "blocks.read_only_allow_delete": false
  }
}'
```

