# [DomainStats](https://github.com/Security-Onion-Solutions/security-onion/wiki/DomainStats)

* [github](https://github.com/MarkBaggett/domain_stats)
* [Dockerfile](https://github.com/SMAPPER/docker_domain_stats)
  * images runs domain_stats.py
  * python service designed to perform mass domain analysis
  * find creation_date of domain
  * identify if domain is a member of Alexa/Cisco Umbrella top 1 million sites
  * queries by logstash

**internet access**
  * does whois lookups on port 43

**disable**
  `/etc/nsm/securityonion.conf` --> `DOMAIN_STATS_ENABLED="no"`
  `sudo sed -i 's|DOMAIN_STATS_ENABLED="yes"|DOMAIN_STATS_ENABLED="no"|g' /etc/nsm/securityonion.conf`

**updating top 1m file**
* `/etc/cron.d/domainstats` 


