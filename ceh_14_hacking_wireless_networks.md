#hacking wireless network

* wireless network: interconnect between nodes without use of wireless
  * information is transmitted using electromagnetic waves such as radio waves

1. cracking WEP network with aircrack-ng for windows
* wireless introduces new set of security issues that did not exist in wired world
  * data packets are airborne and available to anyone with ability to intercept and decode
  * Capturing data is easy, difficulty of decryption determines the security of wireless 
  * WEP ( Wiired Equivalent Privacy) has known issues

* Necessary steps for wireless: 
  * change default SDID of access point
  * dont use wireless routers DHCP: easy to detect IP of internal network if SDID is broadcasted and DHCP is enabled
  * WEP keys can be cracked using Korek and PTW

* airodump-np: capture wireless traffic 
  * capture traffic encrypted using WEP
* aircrack-np GUI: decrypt captured traffic
  * upload traffic captured and start decoding.
  * can get WEP key from
