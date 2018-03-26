# [FreqServer](https://github.com/Security-Onion-Solutions/security-onion/wiki/FreqServer)

* [github](https://github.com/MarkBaggett/MarkBaggett/blob/master/freq/freq_server.py)
* [freq.py](https://github.com/sans-blue-team/freq.py)
  * tool to detecting randomness usng NLP technique rather than pure entropy calculations
  * uses character pair frequency anaysis to determine likelihood of tested strings of characters occuring based updon the chosed frequency tables.
  * useful for detecting high entropy where it shouldn't be
  * discover DNS based DGAs used for malware C2 and exfiltration

* [Dokerfile](https://github.com/SMAPPER/docker_freq_server)

**config**
 * logs: `/var/log/freq_server/`

