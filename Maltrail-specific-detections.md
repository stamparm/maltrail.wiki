### Computrace [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Computrace Agent is a Windows application that has two variants: a small agent and a full-size agent. The Small Agent is a piece of code that is of minimal possible size and maximum extensibility. This module is embedded into BIOS PCI Option ROM or UEFI firmware. According to the US patent 20060272020 by Absolute Software, where it is called a mini CDA (Communications Driver Agent), it was designed to check if the full-function agent is installed and functioning on the system, and if not, load the full function CDA across the Internet from the server.

Reason for detection: Computrace Agent can potentially be unauthorizely re-enabled, when is manually switched off by user.

References:

- https://securelist.com/absolute-computrace-revisited/58278/

### Covenant [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Covenant is a .NET C&C framework, that aims to (ab)use offensive .NET tradecraft capabilities and serve as a collaborative command and control platform for red teamers. Network security analysts should investigate similar detections and determine if such frameworks are authorized to be run inside the organizational network.

References:

* https://github.com/cobbr/Covenant

### DPRK SiliVaccine [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Detection of network connections for North Korea's SiliVaccine anti-virus software. Due to CheckPoint's report: "_One of several interesting factors is that a key component of SiliVaccine’s code is a 10-year-old copy of one of Trend Micro’s, a Japanese company, software components_."

References:

- https://research.checkpoint.com/2018/silivaccine-a-look-inside-north-koreas-anti-virus/
- https://otx.alienvault.com/pulse/5c96b4b5fed1b34723da7b54/

### Pushbug [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Malicious campaign abusing push notifications to impact systems with malfeasant push notifications. This activity to date represents a type of social engineering, bypassing many security controls and potentially obtaining persistence by installing a service worker in the browser.

References:
- https://www.indelible.global/post/pushbug-uncovering-widespread-push-notification-rfc-8030-abuse-in-the-wild

### Python BYOB [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Python BYOB (Build Your Own Botnet) is an open-source project, that provides a library of packages and modules which provide a basic framework for testing the limits of security assets capacity for local network defense.

**Note:** Network security analysts should investigate similar cases to determine if such framework is authorized to run inside the organizational network.

### SocGholish [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Framework, that uses several social engineering themes for impersonating browser updates (Chrome/Firefox), Flash Player updates, Microsoft Teams updates.

References:

- https://www.menlosecurity.com/blog/increase-in-attack-socgholish

### Superfish [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Detection of domains and IP addresses, that are related to Lenovo laptops preinstalled adware, named as Superfish.

References:

- https://twitter.com/shaver/status/568216937181749248
- https://www.myce.com/news/lenovo-laptops-come-with-preinstalled-advertisement-injecting-adware-74290/
- https://thenextweb.com/insider/2015/02/19/lenovo-caught-installing-adware-new-computers/