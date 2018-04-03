## Security Onion

Commands
  * [automating setup](#automating-setup)
  * [services](#services)
  * [config](#config)
  * [new user](#new-user)
  * [firewall](#firewall)
  * [update](#update)
  * [docker containers](#docker-containers)
  * [tools](#tools)
  * [useful files](#useful-files)
    * [bro](#bro)
    * [sensor](#sensor)
    * [snort](#snort)
    * [syslog-ng](#syslog-ng)
    * [ossec](#ossec)
    * [sguil](#sguid)
    * [pulled pork](#pulled-pork)
    * [elasticSearch](#elasticsearch)
    * [kibana](#kibana)
    * [logstash](#logstash)
    * [curator](#curator)
    * [DomainStat](#domainstat)
    * [ElastAlert](#elastalert)
    * [FreqServer](#freqserver)
    * [indices](#indices)
  * [rules](#rules)
  * [alerts](#alerts)

## installation
* donwload latest iso --> verify iso
* format and install
* `sudo sosetup`
   * evaluation mode and experimental mode for elastic stack
   * choose management interface
   * choose monitoring interface
* create credential for OS `sudo adduser <username>`
* create credential for kibana/sguil... `sudo nsm_server_user-add`
* test kibana, squert and squil
* [firewall](#firewall) : `so-allow`
* [email notification](./so_email.md) `so-email`
* beats - all host, exchange, sql, file server, app, smpp-ap/we??, dts, dm, lan, sysaid, qs1
* update snort config: `/etc/nsm/$host-interface/snort.conf`
* update bro config: `/etc/networks.cfg` --> update subnets --> `sudo broctl install` 
   * `sudo broctl diag`

 
## [automating setup](https://github.com/Security-Onion-Solutions/security-onion/wiki/Automating-Setup) 
* automating setup ` sosetup `
* $location `/usr/share/securityonion/sosetup.conf`
  * make a copy before editing `cp $location ~ && nano ~/sosetup.conf`
* another option ` sosetup -w ~/sosetup.conf ` and answer questions
* testing / running setup ` sudo sosetup -f ~/sosetup.conf `
* elastic
  * install `sudo apt install securityonion-elastic`
  * download `sudo so-elastic-download`
  * configure `sudo so-elastic-configure` 
    * create docker network `so-elastic-net`
    * `so-elastic-*`


## services

* general statistics ` sudo sostat | less `
* guided tour of sostat `sudo sostat-quick`
* redacted info `sudo sostat-redacted`
* all services
```bash
sudo service nsm status
sudo service nsm start | stop | restart
```

* squil-server 
```bash 
sudo nsm_server_ps-status
sudo nsm_server_ps-start | stop | restart
```

* sensors
```bash
sudo nsm_sensor_ps-* -?
sudo nsm_sensor_ps-restart
```

* bro
```bash
sudo nsm_sensor_ps-status --only-bro
sudo nsm_sensor_ps-stop --only-bro
```

* ossec_agent
* betsniff-ng
* pcap_agent
* snort_agent-1
* snort-1
* banyard2-1


## docker containers 
* restart all containers `sudo so-elastic-restart | stop | start | status`

```bash
so-curator
so-elastalert
so-kibana
so-logstash
so-elasticsearch
so-domainstats
so-freqserver 
```

## config

* sensor config file `bash /etc/nsm/$host-interface/snort.conf`
* update 
```bash 
$HOME_NET 
EXTERNAL_NET
```

* bro config  file ` /opt/bro/etc/network.cfg`
* create IDS alert ` curl http://testmyids.com `
* sguil -->  GUI
* squert --> https://hostname
* squil `/etc/nsm/securityonion.conf` change `DAYSTOKEEP: 30 (default)`
   *`sudo tail -30 /var/log/nsm/securityonion/sguid.log`

## new user 
add user ` sudo nsm_server_user-add `

## [firewall](https://github.com/Security-Onion-Solutions/security-onion/wiki/firewall)
> new firewall - only 22 open by default

* automate `so-allow`

#### [old firewall](https://github.com/Security-Onion-Solutions/security-onion/wiki/Firewall-old)
* allow
```bash
sudo ufw  allow proto tcp from ip_address to any port 22,443,7734,514,5601
sudo ufw  allow proto udp from ip_address to any port 1514
```
* delete
```bash
sudo ufw delete allow proto tcp from ip_address to any port 22,443,7734,514,5601
sudo ufw delete allow proto udp from ip_address to any port 1514
```
* firewall status `sudo ufw status`

* add rule to docker iptable
```bash
sudo iptables -I DOCKER-USER ! -i docker0 -o docker0 -s ip_address -p tcp --dport 5044 -j ACCEPT
```

* view rule from docker iptable `sudo iptables -L DOCKER-USER rule_num`

* remove rule from docker iptable `sudo iptables -D DOCKER-USER rule_num`

* port number: app
```bash
5601: Kibana
1514/udp: ossec
22: ssh
443: https/ squert/ CapMe / Kibana
514: syslog
9200: elasticsearch
444: 
7734: sguil client
7736: sguil sensor
4505: salt??
4506: salt??
```

## [update](https://github.com/Security-Onion-Solutions/security-onion/wiki/Upgrade)

* byobu --> necessary for updates
  * install byobu `sudo apt-get install byobu`
  * enable byobu `byobu-enable`
* ubuntu and security onion `sudo soup`
* snort/suricata rules `sudo rule-update`
* update pf_ring 
```bash
sudo apt-get update 
sudo apt-get install securityonion-pfring-module 
sudo apt-get dist-upgrade
```
* if snort fails after update `sudo apt-get install --reinstall securityonion-pfring-module`




## tools
* kibana `https://localhost/apt/kibana`
* [Snort GUI](https://bammv.github.io/sguil/index.html)
* squert `https://localhost/squert`
* es indices `curl 'localhost:9200/_cat/indices?v'`


## [useful files](https://github.com/Security-Onion-Solutions/security-onion/wiki/Cheat-Sheet)

### bro             
`/opt/bro`       `/nsm/bro`
  * bro config    `/opt/bro/etc`
  * bro policy    `/opt/bro/share/bro/site/local.bro`
  * bro (errors)  `/nsm/bro/logs/current/stderr.log`
  * bro (archive) `/nsm/bro/logs/yyyy-mm-dd`
  * bro (current) `/nsm/bro/logs/current`
  * bro extracted `/nsm/bro/extracted`

### sensor 
`/etc/nsm/<host-eth0>/sensor.conf`
  * sensor `/var/log/nsm/<host-eth0>/snort0-n.log, banyard2-n.log, netsniff-ng.log`
  * packets from netsniff-ng `/nsm/sensor_data/<host-eth0>/dailylogs`
  * alerts `/nsm/sensor_data/<host-eth0>`

```bash
grep ENABLED /etc/nsm/<host-eth0>/sensor.conf
disable PRADS, PADS and sancp and http_agent --> just coz
```

### snort     
`/etc/nsm/<host-eth0>/snort.conf` 
  * changes `ipvar EXTERNAL_NET !$HOME_NET`
  * `/nsm/sensor_data/<host-eth0>/`

### syslog-ng 
`/etc/syslog-ng/syslog-ng.conf`

### ossec 
`/var/ossec/etc/ossec.conf`
  * ossec `/var/ossec/logs/ossec.log`
  * `/var/ossec/logs/archive/`
  * `/var/ossec/logs/alert/`

### sguil 
`/etc/nsm/securityonion/sguid.conf`
  * sguil email `/etc/nsm/securityonion/sguid.email`

### pulled pork 
`/etc/nsm/pulledpork/pulledpork.conf`

### rules 
* IDS (downloaded by pulled pork) `/etc/nsm/rules/downloaded.rules`
* IDS (local) `/etc/nsm/rules/local.rules`

* maintenance `/etc/cron.d/`

### elasticSearch
  * `/etc/elasticsearch/elasticsearch.yml` -> `/etc/elasticsearch/elasticsearch.yml.bak`
  * `/opt/elastic/src//etc/elasticsearch/elasticsearch.yml` -> `/etc/elasticsearch/elasticsearch.yml`
  * shards: `curl localhost:9200/_cat/shards`
     * 5 lines before and after settings
	`grep -i setting /etc/logstash/logstash-template.json -A 5 -B 5`
	* `number_of_shards`
  * config: `/etc/elasticsearch`
  * config: `/etc/nsm.securityonion.conf` --> `ELASTICSEARCH_HEAP`
  * increase field limit - only to this index
	`curl -XPUT -H'Content-Type: application/json' localhost:9200/logstash-syslog-*/_settings -d'{ "index.mapping.total_fields.limit": 2000 }'`
  * logs: `/var/log/elasticsearch`
  * logging config: `/opt/elastic/src/etc/elasticsearch/log4j2.properties` -> `/etc/elasticsearch/log4j2.properties` 
  * data: `/nsm/elasticsearch`


### kibana
  * `/opt/elastic/src/etc/kibana/kibana.yml` -> `/etc/kibana/kibana.yml`
  * config: `/etc/kibana`
  * config: `/etc/nsm.securityonion.conf`
  * logs: `/var/log/kibana`
  * new plugin - kbn_network
     `sudo mkdir -p /nsm/kibana/plugins`
     `wget -qO- https://github.com/dlumbrer/kbn_network/releases/download/6.0.X-1/network_vis.tar.gz | sudo tar xvz -C /nsm/kibana/plugins`
     `sudo sed -i 's|KIBANA_OPTIONS=""|KIBANA_OPTIONS="--volume /nsm/kibana/plugins:/usr/share/kibana/plugins:ro"|g' /etc/nsm/securityonion.conf`
     `sudo docker stop so-kibana && sudo docker rm so-kibana && sudo so-elastic-start-kibana`

### logstash
  * `/opt/elastic/src/configfiles/*.conf` --> `/etc/logstash/conf.d.available/*.conf`
  * config: `/etc/logstash/logstash.yml`
  * config: `/etc/nsm.securityonion.conf` --> `LOGSTSASH_OPTIONS`
  * custom parsing: `/etc/logstash/custom`--> `/etc/logstash/conf.d`
  * mapping template: `/etc/logstash`
     `logstash-template.json` applies to `logstash-*` indices
     `beats-template.json` applies to `logstash-beats-*` indices
  * verify templates are loaded `curl localhost:9200/_template/logstash?pretty`
  * logging file config: `/etc/logstash/log4js.properties`
     * log files roll over daily
     * delete after 7 days
  * log: `/var/log/logstash/logstash.log`

### curator
  * config: `/opt/elastic/src/etc/curator/config/*.yml` --> `/etc/curator/config/*.yml`
  * config: `/etc/nsm/securityonion.conf`
  * log: `/var/log/curator/curator.log`
  * jobs (every min): `/etc/cron.d/`

### domainstat 
  * config; `/etc/nsm/securityonion.conf`
  * logs: `/var/log/domain_stats/`
  * jobs: `/etc/cron.d/domainstats`
  * kibana: dashboard --> "DNS- Baby Domain Requests"

### elastAlert
  * config: `/opt/elastic/src/etc/elastalert/rules\*.yml` --> `/etc/elastalert/rules/*.yml`
  * rules: `/etc/elastalert/rules`
  * log `/var/log/elastalert/elastalert_stderr.log`

### freqServer
 * logs: `/var/log/freq_server/`
 * Kibana: Dashboard --> "DNS - Highest registered domain frequency analysis"
		--> "* frequency analysis"

### indices
  * ElastAlert: `index: *:elastalert_status`
  * Alert Data: `type:snort` `/etc/logstash/conf.d/1033_preprocess_snort.conf`
  * bro
    * `type: bro_conn` `/etc/logstash/conf.d/1100_preprocess_bro_conn.conf`
    * `type: bro_*` `/etc/logstash/conf.d/*.conf`
  * beats `logstash-beats-*`

### beats
 * `so-allow` --> b
 * Windows: `c:\\program files\filebeat\filebeat.log`
 * linux: `/var/log/filebeat/filebeat`
 * Windows: `c:\\program files\winlogbeat\winlogbeat.log`

* something `/nsm/administration.conf`





```bash
WHITE_LIST_PATH
BLACK_LIST_PATH
RULE_PATH
SO_RULE_PATH
PREPROC_RULE_PATH
```





## [alerts](https://github.com/Security-Onion-Solutions/security-onion/wiki/ManagingAlerts)

## [apache]

## [my-sql]
* configure mySQL `echo "debconf debconf/frontend select noninteractive" | sudo debconf-set-selections`
* [mysql tuning](https://github.com/Security-Onion-Solutions/security-onion/wiki/MySQLTuning)
* my sql / db server: table 'securityonion.db.sancp does not exisits
* /etc/nsm/server-eth0/sensor.conf --> enable PRADS for mysql



