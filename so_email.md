# email

* onion way
  * copy email config file to desktop ` cp /usr/share/securityonion/so-email.conf ~/`
  * edit ~/so-email.conf
  * config `sudo so-email -f ~/so-email.conf`



* os way using nullmailer
  * mail server `sudo apt-get install nullmailer`
  * change domain of sender: `sudo vim /etc/mailname`\
  * sguil email config `/etc/sguil/sguil.conf`
  * ossec `/var/ossec/etc/ossed.conf`