# [bro](http://bro-ids.org/)

 [bro manual](https://www.bro.org/sphinx/)


## Existing systems
* tcpdump --> packet capture
* wireshark -- > traffic inspection
* snort --> IDS
* netflow / syslog --> log recording

python and pearl tie stuff together, aggregate, correlate to get to interesting stuff

## What is Bro?
provides packet capture, traffic inspection, attack detection, log recording as well as flexible scripting language and works with python

* fundamentally different from other IDS
* real time network analysis
* policy neutral
* highly stateful
* suports forensics
* command line utility
* bro came out of research projects

* open source network monitoring 
  * used in splunk
  * using in security onion

## Architecture
Network --> (Packets) --> Event Engine (Protocol Decoding) --> (events) --> Policy Script Interpreter (Analysis Logic) --> (logs)(notification) --> user
 
## Basic Toolbox
1. awk
2. head /tail
3. sort 
4. uniq
5. bro-cut
