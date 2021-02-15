### Bad history [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Related Maltrail based:

- [bad_history](https://github.com/stamparm/maltrail/blob/master/trails/static/suspicious/bad_history.txt) [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

### Bad reputation [![medium](https://img.shields.io/badge/low-gray.svg)]()

IP addresses that are known to be used for perpetrating brute force attacks, web attacks and any other form of unwanted behavior toward Internet exposed services.

### Bad service [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Special type of trails, containing addresses for malicious web-pages which provide various services, tools, malware collections (etc.), that can be used to compromise the local system(s).

Related Maltrail bases:

- [bad_service](https://github.com/stamparm/maltrail/blob/master/trails/static/malicious/bad_service.txt) [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

### Bad WPAD [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

WPAD is short for *Web Proxy Autodiscovery Protocol*, a system that makes it easy for organisations to configure the many web browsers inside their network. It allows computers to automatically discover Web proxy configurations and is primarily used in networks where clients are only allowed to communicate to the outside world through a proxy - which is the case in most enterprises.

The *.company.example* domain is private to the organisation’s network and DNS lookups for *\*.company.example* domains are supposed to be answered by the organisation’s own DNS servers. Unfortunately it doesn’t always work out that way. If a web browser finds itself on another network, one where the DNS servers don't know how to respond to queries for *.company.example*, those queries may be escalated to public DNS servers.

This is dangerous because if attackers were able to purchase the domain name *.company.example* they could put up a website at *wpad.company.example* and publish their own [PAC-file](https://github.com/stamparm/maltrail/wiki/Trail-types#proxy-changer-) that tells browsers to use the attacker’s proxy server.

Events with bad WPAD trails are pointing to events where local machine tried to contact one such domain, known to capture these kind of requests.

References:

* https://www.trendmicro.com/en_us/research/16/h/badwpad-doubtful-legacy-wpad-protocol.html
* https://nakedsecurity.sophos.com/2016/05/25/when-domain-names-attack-the-wpad-name-collision-vulnerability/

Related Maltrail based:

- [bad_wpad](https://github.com/stamparm/maltrail/blob/master/trails/static/suspicious/bad_wpad.txt) [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

### Config File Access [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Specaial case of [Potential directory traversal](https://github.com/stamparm/maltrail/wiki/Trail-types#potential-directory-traversal-) нeuristic detection, that tracks attacker's attempt to read configuration files on target system.

### Consonant threshold no such domain [![medium](https://img.shields.io/badge/medium-yellow.svg)]()
### Covenant [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Covenant is a .NET command and control framework, that aims to highlight the attack surface of .NET, make the use of offensive .NET tradecraft easier, and serve as a collaborative command and control platform for red teamers.

Covenant is an ASP.NET Core, cross-platform application that includes a web-based interface that allows for multi-user collaboration.

**Note:** Security officer should investigate case of Covenant detection to determine, if such framework is authorized to run inside the LAN.

Related Maltrail bases:

- [covenant](https://github.com/stamparm/maltrail/blob/master/trails/static/malicious/covenant.txt)[![medium](https://img.shields.io/badge/medium-yellow.svg)]()

### Entropy threshold no such domain [![medium](https://img.shields.io/badge/medium-yellow.svg)]()
### Excessive no such domain [![medium](https://img.shields.io/badge/medium-yellow.svg)]()
### IPinfo [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Related Maltrail bases:

- [ipinfo](https://github.com/stamparm/maltrail/blob/master/trails/static/suspicious/ipinfo.txt)[![medium](https://img.shields.io/badge/medium-yellow.svg)]()
### Known attacker [![medium](https://img.shields.io/badge/low-gray.svg)]()
### Long domain [![medium](https://img.shields.io/badge/medium-yellow.svg)]()
### Mass scanner [![medium](https://img.shields.io/badge/low-gray.svg)]()
### Parking site [![medium](https://img.shields.io/badge/medium-yellow.svg)]()
### Potential directory traversal [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection, that tracks attacker's attempt to read arbitrary files, that are stored outside the web root folder on the server, via web security vulnerabilities. See also [Config File Access](https://github.com/stamparm/maltrail/wiki/Trail-types#config-file-access-) chapter.

References:
- https://owasp.org/www-community/attacks/Path_Traversal

### Potential DNS Changer [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection, that tracks attempts to substitute DNS-server address(-es) in routers, vulnerable to [DNS Hijacking](https://en.wikipedia.org/wiki/DNS_hijacking) via HTTP-requests.

The most famous malicious campaigns, that use DNS Hijacking attacks:

- [Android RoamingMantis](https://securelist.com/roaming-mantis-uses-dns-hijacking-to-infect-android-smartphones/85178/)
- [GhostDNS](https://blog.netlab.360.com/70-different-types-of-home-routers-all-together-100000-are-being-hijacked-by-ghostdns-en/)

Related Maltrail bases:

- [android_roamingmantis](https://github.com/stamparm/maltrail/blob/master/trails/static/malware/android_roamingmantis.txt) [![high](https://img.shields.io/badge/high-red.svg)]()
- [ghostdns](https://github.com/stamparm/maltrail/blob/master/trails/static/malware/ghostdns.txt) [![high](https://img.shields.io/badge/high-red.svg)]()
- [rogue_dns](https://github.com/stamparm/maltrail/blob/master/trails/static/malicious/rogue_dns.txt)[![medium](https://img.shields.io/badge/medium-yellow.svg)]()

### Potential infection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection, that tracks attempts of multiple simultaneous connections to target IP address(-es) via specific TCP ports, which were met in security reports on various malware infections via vulnerabilities in system service ports.

The most famous case was in April 2017, when ```Shadow Brokers``` hacker group released an SMB vulnerability named “EternalBlue,” a part of [Microsoft Security Bulletin MS17-010](https://docs.microsoft.com/en-us/security-updates/securitybulletins/2017/ms17-010) .

[WannaCry ransomware](https://github.com/stamparm/maltrail/blob/master/trails/static/malware/wannacry.txt) takes advantage of this vulnerability to compromise Windows machines, load malware, and propagate to other machines in a network. The attack uses SMB version 1 and TCP port 445 to propagate.

References:

- https://www.fireeye.com/blog/threat-research/2017/05/smb-exploited-wannacry-use-of-eternalblue.html

On the other hand ```potential infection``` detection can be as a result of running a port-scanning tool inside the LAN.

**Note:** Security officer should investigate such case to determine if such tool is authorized to run inside the LAN.

### Potential iot-malware download [![high](https://img.shields.io/badge/high-red.svg)]()

Heuristic detection, that detects attempts to download malicious files for Internet-of-Things (IOT) operation systems.

Related Matrail bases:
- [elf_gafgyt](https://github.com/stamparm/maltrail/blob/master/trails/static/malware/elf_gafgyt.txt) [![high](https://img.shields.io/badge/high-red.svg)]()
- [elf_mirai](https://github.com/stamparm/maltrail/blob/master/trails/static/malware/elf_mirai.txt) [![high](https://img.shields.io/badge/high-red.svg)]()

### Potential proxy probe [![medium](https://img.shields.io/badge/medium-yellow.svg)]()
### Proxy [![medium](https://img.shields.io/badge/medium-yellow.svg)]()
### Proxy changer [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

`PAC-file` (Proxy Auto Config) is a JavaScript-scenario with description of the logic by which the browser will determine how to connect to the target URL. Works as a part of [Web Proxy Auto Discovery protocol](https://github.com/stamparm/maltrail/wiki/Trail-types#bad-wpad-) .

Related Maltrail bases:

- [bad_proxy](https://github.com/stamparm/maltrail/blob/master/trails/static/malicious/bad_proxy.txt) [![medium](https://img.shields.io/badge/medium-yellow.svg)]()
- [proxychanger](https://github.com/stamparm/maltrail/blob/master/trails/static/malicious/proxychanger.txt) [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

### Pushbug [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

### Python BYOB [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Python BYOB (Build Your Own Botnet) is an open-source project, that provides a library of packages and modules which provide a basic framework for security researchers and developers looking to roll-up their sleeves and get some hands-on experience defending networks against a simulated botnet roll-out with realistic droppers that will test the limits of security assets capacity to defend LAN.

**Note:** Security officer should investigate case of Python BYOB detection to determine, if such framework is authorized to run inside the LAN.

Related Maltrail bases:

- [python_blob](https://github.com/stamparm/maltrail/blob/master/trails/static/malicious/python_byob.txt) [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

### Sinkholed [![high](https://img.shields.io/badge/high-red.svg)]()
### TDS (e.g. BlackTDS or SutraTDS) [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Related Maltrail bases:

- [black_tds](https://github.com/stamparm/maltrail/blob/master/trails/static/malicious/black_tds.txt) [![medium](https://img.shields.io/badge/medium-yellow.svg)]()
- [sutra_tds](https://github.com/stamparm/maltrail/blob/master/trails/static/malicious/sutra_tds.txt) [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

### Tor Exit Node [![medium](https://img.shields.io/badge/medium-yellow.svg)]()