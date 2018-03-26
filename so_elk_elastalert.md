#  [ElastAlert](https://github.com/Security-Onion-Solutions/security-onion/wiki/ElastAlert)

* [docs](http://elastalert.readthedocs.io/en/latest/elastalert.html#overview)
  * simple framework for alerting on anomalies, spikes or other pattern of interest from data in Elasticsearch
  * queries ElasticSearch
  * output to Slack, Email ...


**Config**
* rules: `/etc/elastalert/rules`
* log `/var/log/elastalert/elastalert_stderr.log`

**each rule file**
 * slack
```bash
alert:
- "slack":
    slack_webhook_url: "https://hooks.slack.com/services/YOUR_WEBHOOK_URI"
```

* Email -Internal
```bash
alert:
- "email"
email:
- "youremail@yourcompany.com"
smtp_host: "your_company_smtp_server"
smtp_port: 25
from_addr: "elastalert@yourcompany.com"
```
* only count number of hits for a match
`use_count_query:true`
