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

## 3. Tags. Creation, deletion, redaction, and filtering

_Summary_: Tags mechanism allows users to define specific notes for trails to build personal filters on various detection recognition.

### 3.1. Tag creation

_Preambule_: When creating a tag or set of tags, one should remember, that Maltrail tag mechanism supports Latin alphabet symbols and ```_``` sign only. Symbols of other alphabets and math-signs are ignored.

- To create a new tag or set of tags, do:

1) In Maltrail GUI move the mouse to ```tags``` column.
2) Press left-mouse button inside a desired cell.
3) Write the text you need.
4) Finish tag creation by pressing Enter or by clicking somewhere else on the page.

- To create a set of tags, do 1)-4) by a number of tags you need for the current trail: 

![](https://user-images.githubusercontent.com/7167300/109404506-723f1680-796f-11eb-94ca-853105f388e0.jpg)

### 3.2. Tag deletion

To delete a target tag, move the mouse on it and press middle-mouse button/mouse-wheel.

### 3.3. Tag modification

Tag can only be deleted or created.

### 3.4. Tags as Filters

User can filter Maltrail detection list with one or several tags by clicking on the respective tag in series:

![](https://user-images.githubusercontent.com/7167300/109404270-1bd0d880-796d-11eb-92e1-dffec9d1876b.jpg)

Here the user has clicked in series ```tag1```, ```tag2```, and ```tag_3``` respectively to build a relevant filter for Maltrail detection list.

## 4. How to report about Maltrail false positive detection

In case, if you sure, that Matrail does a false positive detection, you can inform Matrail developers in several ways:

1) By putting an [Issue](https://github.com/stamparm/maltrail/issues) with a brief description of why Maltrail detection incorrect is.
2) By putting a [Pull request](https://github.com/stamparm/maltrail/pulls) with patch and a brief description why Maltrail detection incorrect is.
3) In Maltrail GUI right-mouse click on a respective detection line and choosing "Report false positive" option. Details will be sent to Maltrail developers for additional analysis.

![](https://user-images.githubusercontent.com/7167300/109492815-33ef4780-7a94-11eb-8dd6-390964a552cb.png)

## 5. How to hide threat details from Maltrail detection list

In case, if you want to hide some threat in Maltrail detection list, do right-mouse click on a respective detection line and choose "Hide threat" option.

![](https://user-images.githubusercontent.com/7167300/109492451-b1ff1e80-7a93-11eb-8c1e-ae667399d408.png)

To revert hidings, one should do **Tools** -> **Flush local storage** algorithm:

![](https://user-images.githubusercontent.com/7167300/111150334-a254ff00-8596-11eb-88ca-4781c8cf218e.png)