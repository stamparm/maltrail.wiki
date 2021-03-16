## 1. Setting up centralized update-server for multi-sensor Maltrail installation

_Given:_ One system with installed Maltrail server and couple of client machines with Maltrail sensor to be run.

- Maltrail server is installed on a machine with IP ```192.168.10.1```.
- Maltrail sensors are on machines with IP ```192.168.10.2```, ```192.168.10.3``` and ```192.168.10.4``` respectively.

_Task:_ To build centralized update-proxy for all client machines with Maltrail sensor to be run.

_Solution:_

- On server side ```192.168.10.1``` do:

1) In `[Server]` section of `/maltrail.conf` configuration file switch `USE_SERVER_UPDATE_TRAILS false` option to `USE_SERVER_UPDATE_TRAILS true` status and activate option `UDP_PORT 8337` by removing commenting sign `#`.
2) Save changes in `/maltrail.conf` configuration file and run Maltrail server with ```python server.py``` command.

- On client side ```192.168.10.2```, ```192.168.10.3``` and ```192.168.10.4``` do:

1) In `[Sensor]` section of `/maltrail.conf` configuration file activate `UPDATE_SERVER http://192.168.10.1:8338/trails` and `LOG_SERVER 192.168.10.1:8337`options.
2) Save changes in `/maltrail.conf` configuration file and run Maltrail sensor with ```python sensor.py``` command on each machine.

![Maltrail Centralized Update-Server](https://user-images.githubusercontent.com/7167300/108638794-ab701600-7499-11eb-9e5e-7751c73e57eb.png)

## 2. Setting up Maltrail as an Intrusion Prevention System (IPS)

Basically, Maltrail is designed as an Intrusion Detection System (IDS). This means, that Maltrail just detects threats only with no further actions on blocking them.

Nevertheless, Maltrail provides a mechanism, which allows it to be used as an Intrusion Prevention System (IPS) too.

In `[Server]` section of configuration file `maltrail.conf` user can find option `FAIL2BAN_REGEX`.

This option contains the regular expression (e.g. ```attacker|reputation|potential[^"]*(web scan|directory traversal|injection|remote code)|spammer|mass scanner```) to be used in `/fail2ban` web calls for extraction of today's attacker source IPs.

This allows the usage of IP blocking mechanisms (e.g. `fail2ban`, `iptables` or `ipset`) by periodic pulling of blacklisted IP addresses from a remote location.

- Example (works in Linux systems only):
```
#!/bin/bash
ipset -q flush maltrail
ipset -q create maltrail hash:net
for ip in $(curl http://127.0.0.1:8338/fail2ban 2>/dev/null | grep -P '^[0-9.]+$'); do ipset add maltrail $ip; done
iptables -I INPUT -m set --match-set maltrail src -j DROP
```

Save this script as, for example, as ```/opt/maltrail/maltrail-ips.sh``` and make it executable by ```chmod +x /opt/maltrail/maltrail-ips.sh``` command.

This script could be run as a root cronjob on a minute basis:

1. Open bash-shell terminal and do `sudo crontab -eu root` command.
2. Put ```* * * * * root /opt/maltrail/maltrail-ips.sh``` and save current configuration for ```crontab``` file.
