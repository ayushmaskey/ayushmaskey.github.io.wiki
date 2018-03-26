# [curator](https://github.com/Security-Onion-Solutions/security-onion/wiki/Curator)
* runs as docker container
* runs every minute and controlled by cron jobs `/etc/cron.d/`
* activity log `/var/log/curator/curator.log`
* curator closes indices older than 30 days
   `/etc/nsm/securityonion.conf` --> `CURATOR_CLOSE_DAYS`
* deletes old indices whenn disk starts getting full
   `/etc/nsm/securityonion.conf` --> `LOG_SIZE_LIMIT`

* [elastic curator](https://www.elastic.co/guide/en/elasticsearch/client/curator/5.1/about.html#about)
  * helps curate or manage es indices and snapshots
    * obtaining full list of indices (or snapshots) from cluster
    * iterate through user-defined filters to progressively remove indices
    * perform actions which remain in actionable list
