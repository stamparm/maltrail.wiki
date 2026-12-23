## 1. Setting up Maltrail as an Intrusion Prevention System (IPS)

Basically, Maltrail is designed as an Intrusion Detection System (IDS). This means, that Maltrail just detects threats only with no further actions on blocking them.

Nevertheless, Maltrail provides a mechanism, which allows it to be used as an Intrusion Prevention System (IPS) too.

The server gives out today's attackers as a plain list of IP addresses at `/fail2ban`. Two settings decide what is on it and who gets it. They are in the dashboard's **Settings** in Maltrail 4.0, and in `/etc/maltrail.conf` before that:

- `FAIL2BAN_REGEX` says which events make a source an attacker. The default covers known attackers, web scans, injections and mass scanners.
- `FAIL2BAN_ALLOWLIST` says who may ask for the list. The default is this machine and private networks.

This allows the usage of IP blocking mechanisms (e.g. `fail2ban`, `iptables` or `ipset`) by periodic pulling of blacklisted IP addresses from a remote location.

- Example (works in Linux systems only):
```
#!/bin/bash
ipset -q flush maltrail
ipset -q create maltrail hash:net
for ip in $(curl http://127.0.0.1:8338/fail2ban 2>/dev/null | grep -P '^[0-9.]+$'); do ipset add maltrail $ip; done
iptables -C INPUT -m set --match-set maltrail src -j DROP 2>/dev/null || iptables -I INPUT -m set --match-set maltrail src -j DROP
```

Save this script as, for example, as ```/opt/maltrail/maltrail-ips.sh``` and make it executable by ```chmod +x /opt/maltrail/maltrail-ips.sh``` command.

This script could be run as a root cronjob on a minute basis:

1. Open bash-shell terminal and do `sudo crontab -eu root` command.
2. Put ```* * * * * /opt/maltrail/maltrail-ips.sh``` and save current configuration for ```crontab``` file.

```systemd-way``` for periodical run of ```/opt/maltrail/maltrail-ips.sh``` described [here](https://github.com/MikhailKasimov/systemd-based-maltrail-ips-mechanism).

## 2. Setting up centralized Maltrail server log-collector for multi-sensor Maltrail installation

_Given_: One system with installed Maltrail server and couple of client machines with Maltrail sensor to be run.

- Maltrail server is installed on a machine with IP ```192.168.10.1```.
- Maltrail sensors are on machines with IP ```192.168.10.2```, ```192.168.10.3``` and ```192.168.10.4``` respectively.

_Task_: To build centralized log collecting from all client machines with Maltrail sensor installed to Maltrail server.

_Solution_:

- On server side ```192.168.10.1```:

```
sudo maltrail set UDP_ADDRESS 192.168.10.1
```

- On client side ```192.168.10.2```, ```192.168.10.3``` and ```192.168.10.4```:

```
sudo maltrail set LOG_SERVER 192.168.10.1:8337
```

They take the change over within a few seconds. The sensors appear in the **Sensors** window of the dashboard within a few minutes. Set the same `LOG_SERVER_SECRET` on all four machines, so nobody else can send events to your server.

In Maltrail 3.x the same settings are in `/etc/maltrail.conf`. There `UDP_PORT 8337` has to be activated on the server too, and the services restarted: `sudo systemctl restart maltrail-server` or `maltrail-sensor`.

## 3. Offline analysis of ```.pcap``` files

Maltrail has a fuctionality of analysis of ```.pcap``` files via sensor component.

What is ```.pcap``` file itself?

```.pcap``` file is a data file created using the software and it contains the packet data of a network (traffic, status). And this means data of any ```.pcap``` file could be checked for possible presence of malicious network traffic trails.

Maltrail sensor component has special commandline parameter ```-r```, that allows to specify the path to target ```.pcap``` file, that should be checked forpossible presence of malicious trails.

For demostration purposes let's take a ```.pcap``` file, which wittingly contains ```Remcos RAT``` signs: https://www.malware-traffic-analysis.net/2017/12/22/index.html

To get results of checking Maltrail is able to output them in web-GUI and/or terminal console.

* **Sensor web-GUI output**

a) Run ```sudo maltrail-sensor --offline -r /home/k_mikhail/2017-12-22-malspam-pushing-RemcosRAT.pcap```

![Web-GUI output for pcap file analisys](https://user-images.githubusercontent.com/7167300/164889333-c15182d5-e610-4e7f-af35-8ea643c05396.png)

As one can see, Maltrail successfully has found ```Remcos RAT``` control centre connections by its IP:port combination and dynamic DNS domain (```remcos (malware)``` verdict) and some other domains, that distribute malware (perhaps, not only ```Remcos RAT```. That's the reason of having ```generic (malware)``` verdict for them).

* **Sensor terminal console output**

b) Run ```sudo maltrail-sensor --offline --console -r /home/k_mikhail/2017-12-22-malspam-pushing-RemcosRAT.pcap```

![Terminal console output for pcap file analisys](https://user-images.githubusercontent.com/7167300/164774293-8d9b2068-306c-4b28-a1bd-3e770e23afe8.png)

As one can see, Maltrail also successfully has found all malicious signs mentioned above and put respective information to terminal console.

**Note**: Details of CLI parameters used in this article are described in [CLI-management-for-Maltrail](https://github.com/stamparm/maltrail/wiki/CLI-management-for-Maltrail) Wiki-chapter.

* **Resume**

All considered variants of displaying results of ```.pcap``` file are workable and could be applied for reditecting to external tools for futher parsing, analysis and storaging.