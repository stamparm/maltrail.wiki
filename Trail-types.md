### Bad history [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Domains having a bad history because of known usage for malicious purposes in past.

### Bad reputation [![medium](https://img.shields.io/badge/low-gray.svg)]()

IP addresses that are known to be used for perpetrating brute force attacks, web attacks and any other form of unwanted behavior toward Internet exposed services.

### Bad service [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Special type of trails, containing addresses for malicious web-pages which provide various services, tools, malware collections (etc.), that can be used to compromise the local system(s).

### Bad WPAD [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

WPAD is short for *Web Proxy Autodiscovery Protocol*, a system that makes it easy for organisations to configure the many web browsers inside their network. It allows computers to automatically discover Web proxy configurations and is primarily used in networks where clients are only allowed to communicate to the outside world through a proxy - which is the case in most enterprises.

The *.company.example* domain is private to the organisation’s network and DNS lookups for *\*.company.example* domains are supposed to be answered by the organisation’s own DNS servers. Unfortunately it doesn’t always work out that way. If a web browser finds itself on another network, one where the DNS servers don't know how to respond to queries for *.company.example*, those queries may be escalated to public DNS servers.

This is dangerous because if attackers were able to purchase the domain name *.company.example* they could put up a website at *wpad.company.example* and publish their own [PAC-file](https://github.com/stamparm/maltrail/wiki/Trail-types#proxy-changer-) that tells browsers to use the attacker’s proxy server.

Events with bad WPAD trails are pointing to events where local machine tried to contact one such domain, known to capture these kind of requests.

References:

* https://www.trendmicro.com/en_us/research/16/h/badwpad-doubtful-legacy-wpad-protocol.html
* https://nakedsecurity.sophos.com/2016/05/25/when-domain-names-attack-the-wpad-name-collision-vulnerability/

### Config file access [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Special case of [Potential directory traversal](https://github.com/stamparm/maltrail/wiki/Trail-types#potential-directory-traversal-) heuristics, that detects attacker's attempts to read configuration files on target system.

### Consonant threshold no such domain [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Contacted non-existing domain name having an unusually high ratio of consonants, characteristics found in malicious (e.g. DGA) domains.

### Covenant [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Covenant is a .NET C&C framework, that aims to (ab)use offensive .NET tradecraft capabilities and serve as a collaborative command and control platform for red teamers. Network security analysts should investigate similar detections and determine if such frameworks are authorized to be run inside the organizational network.

References:

* https://github.com/cobbr/Covenant

### Entropy threshold no such domain [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Contacted non-existing domain name having an unusually high entropy, characteristics found in malicious (e.g. DGA) domains.

### Excessive no such domain [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Contacted non-existing domain name having an unusually high number of queries.

### IPinfo [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Special type of Internet services known to be (ab)used by malware for geolocating the infected victims.

References:

* https://www.sans.org/reading-room/whitepapers/malicious/random-ip-lookups-anything-38405

### Known attacker [![medium](https://img.shields.io/badge/low-gray.svg)]()

A number of organizations maintain reputation lists of IP addresses operated by known attackers, such as spammers, malware distributors, and botnets. Maltrail leverages this kind of information from multiple reputation lists to help you identify requests from such malicious IP addresses.

References:

- https://docs.aws.amazon.com/solutions/latest/aws-waf-security-automations/capabilities.html

### Long domain [![medium](https://img.shields.io/badge/medium-yellow.svg)]()
### Mass scanner [![medium](https://img.shields.io/badge/low-gray.svg)]()
### Parking site [![medium](https://img.shields.io/badge/medium-yellow.svg)]()
### Potential data leakage [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of sensitive data leakage, where unauthorized transmission of data occurs from within an organization to an external destination or recipient.

References:

- https://www.forcepoint.com/cyber-edu/data-leakage

### Potential directory traversal [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attacker's attempt to read arbitrary server files, stored outside the web root folder on the server, via (unknown) web security vulnerabilities. See also [Config File Access](https://github.com/stamparm/maltrail/wiki/Trail-types#config-file-access-) chapter.

References:
- https://owasp.org/www-community/attacks/Path_Traversal

### Potential DNS changer [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts to substitute DNS-server settings in routers, vulnerable to [DNS Hijacking](https://en.wikipedia.org/wiki/DNS_hijacking) via HTTP-requests.

References:

- https://securelist.com/roaming-mantis-uses-dns-hijacking-to-infect-android-smartphones/85178/
- https://blog.netlab.360.com/70-different-types-of-home-routers-all-together-100000-are-being-hijacked-by-ghostdns-en/

### Potential infection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection, that tracks attempts of multiple simultaneous connections to target IP address(-es) via specific TCP ports, which were met in security reports on various malware (e.g. worm) infections, via vulnerabilities in system service ports.

The most famous case was in April 2017, when ```Shadow Brokers``` hacker group released an SMB vulnerability named “EternalBlue”, described in [Microsoft Security Bulletin MS17-010](https://docs.microsoft.com/en-us/security-updates/securitybulletins/2017/ms17-010) .

References:

- https://www.fireeye.com/blog/threat-research/2017/05/smb-exploited-wannacry-use-of-eternalblue.html
- https://digital.nhs.uk/cyber-alerts/2017/cc-1411

### Potential iot-malware download [![high](https://img.shields.io/badge/high-red.svg)]()

Heuristic detection, that tracks attempts to download malicious files for Internet-of-Things (IOT) operation systems.

### Potential LDAP injection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of LDAP injection attacks.

_LDAP Injection_ is an attack used to exploit web-based applications that construct LDAP statements based on user input. When an application fails to properly sanitize user input, it’s possible to modify LDAP statements using a local proxy. This could result in the execution of arbitrary commands such as granting permissions to unauthorized queries, and content modification inside the LDAP tree. The same advanced exploitation techniques available in SQL Injection can be similarly applied in LDAP injection.

References:

- https://owasp.org/www-community/attacks/LDAP_Injection
- https://cheatsheetseries.owasp.org/cheatsheets/LDAP_Injection_Prevention_Cheat_Sheet.html

### Potential proxy probe [![medium](https://img.shields.io/badge/medium-yellow.svg)]()
### Proxy [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

### Potential PHP injection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of PHP injection attacks.

_PHP injection_ is the general term for attack types which consist of injecting arbitrary PHP code that should be executed by the vulnerable application. This type of attack exploits poor handling of untrusted data.

References:

- https://portswigger.net/kb/issues/00100c00_php-code-injection
- https://owasp.org/www-community/attacks/Code_Injection

### Potential port scanning [![medium](https://img.shields.io/badge/low-gray.svg)]()

Heuristic detection that tracks attempts of port scanning execution.

_Port scanning_ is one of the most popular forms of remote reconnaissance, helping attackers determine which server ports are available for potential compromise.

References:

- https://www.datto.com/library/what-is-port-scanning

### Potential remote code execution [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of remote code execution attacks.

_Remote Code Execution (RCE)_ is the general term for attack types which consist of injecting arbitrary OS code that should be executed by the vulnerable application. In case of a success, it can lead to a full compromise of the vulnerable web application, web server or even entire target system.

References:

- https://www.netsparker.com/blog/web-security/remote-code-evaluation-execution/

### Potential SQL injection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of SQL injection attacks.

_SQL injection_ attack consists of insertion or “injection” of a SQL query via the input data from the client to the application. A successful SQL injection exploit can lead to compromise of sensitive data from the database, modification of database data, execution of administration operations on the database, etc.

References:

- https://owasp.org/www-community/attacks/SQL_Injection

### Potential web scan [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of web scanning attempts.

_Web scan_ represents the initial phase of an attack on web applications. During this phase, the attacker gathers information about the site's structure (pages, parameters, etc.) and the supporting infrastructure (operating system, databases, etc.) Additionally, target sites are scanned for known vulnerabilities in infrastructure software based on gathered information.

Reference:

- https://www.imperva.com/learn/application-security/site-scanning-probing/

### Potential XML injection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of XML attacks execution.

_XML Injection_ is an attack technique used to manipulate or compromise the logic of an XML application or service. The injection of unintended XML content and/or structures into an XML message can alter the intend logic of the application.

References:

- http://projects.webappsec.org/w/page/13247004/XML%20Injection

### Potential XSS injection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of XSS attack execution.

_Cross-Site Scripting (XSS)_ attacks are a type of injection, in which malicious scripts are injected into otherwise benign and trusted websites. XSS attacks occur when an attacker uses a web application to send malicious code, generally in the form of a browser side script, to a different end user. Successful attack can lead to session hijacking, execution of arbitrary actions without the user's knowledge and/or stealing of any other sensitive information retained from the browser.

References:

- https://owasp.org/www-community/attacks/xss/
- https://owasp.org/www-community/Types_of_Cross-Site_Scripting

### Potential XXE injection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of XXE attacks execution.

_XML External Entity (XXE)_ attack is a type of attack against an application that parses XML input. This attack occurs when XML input containing a reference to an external entity is processed by a weakly configured XML parser. This attack may lead to the disclosure of confidential data, denial of service, server side request forgery, port scanning from the perspective of the machine where the parser is located, and other system impacts.

References:

- https://owasp.org/www-community/vulnerabilities/XML_External_Entity_(XXE)_Processing

### Pushbug [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Malicious campaign abusing push notifications to impact systems with malfeasant push notifications. This activity to date represents a type of social engineering, bypassing many security controls and potentially obtaining persistence by installing a service worker in the browser.

References:
- https://www.indelible.global/post/pushbug-uncovering-widespread-push-notification-rfc-8030-abuse-in-the-wild

### Python BYOB [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Python BYOB (Build Your Own Botnet) is an open-source project, that provides a library of packages and modules which provide a basic framework for testing the limits of security assets capacity for local network defense.

**Note:** Network security analysts should investigate similar cases to determine if such framework is authorized to run inside the organizational network.

### Sinkholed [![high](https://img.shields.io/badge/high-red.svg)]()
### TDS (e.g. BlackTDS or SutraTDS) [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

TDS (Traffic Direction System) is a specialized system used for directing victim's traffic to cash in on referrals. Problem is that those systems are often abused for malicious purposes, such as redirecting users to exploit kits (EK) or drive-by download sites.

References:
- https://www.trendmicro.es/media/misc/malware-distribution-tools-research-paper-en.pdf

### Tor exit node [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Synonym: Tor exit relay. A Tor exit node is the last Tor node that traffic passes through in the Tor network before exiting onto the Internet.

The Tor network provides adversaries with a multitude of source locations from which to conduct malicious activities against their targets. By ensuring that different Tor exit nodes are used, adversaries are able to make it more difficult for defenders to correlate activity (as the adversary may use thousands of different Tor exit nodes to conduct their operations), block activity (blocking individual IP addresses is ineffective when adversaries can counter the move easily), avoid takedown and other lawful mechanisms aimed at disrupting malicious activity, and create barriers to attribution.

**Q1:** Should I run an Tor exit relay from my home?

**A1:** No. If law enforcement becomes interested in traffic from your Tor exit relay, it's possible that officers will seize your computer. For that reason, it's best not to run your Tor exit relay in your home or using your home Internet connection.

Instead, consider running your exit relay in a commercial facility that is supportive of Tor. Have a separate IP address for your Tor exit relay, and don't route your own traffic through it.

Of course, you should avoid keeping any sensitive or personal information on the computer hosting your Tor exit relay, and you never should use that machine for any illegal purpose.

**Q2:** Should I tell my ISP that I'm running an Tor exit relay?

**A2:** Yes. Make sure you have a Tor-friendly ISP that knows you're running an Tor exit relay and supports you in that goal. This will help ensure that your Internet access isn't cut off due to abuse complaints. The Tor community maintains a list of ISPs that are particularly Tor-savvy, as well as ones that aren't.

**Q3:** Is it a good idea to let others know that I'm running an Tor exit relay?

**A3:** Yes. Be as transparent as possible about the fact that you're running an Tor exit relay. If your exit traffic draws the attention of the government or disgruntled private party, you want them to figure out quickly and easily that you are part of the Tor network and not responsible for the content. This could mean the difference between having your computer seized by law enforcement and being left alone.

References:

- https://2019.www.torproject.org/eff/tor-legal-faq.html.en
- https://www.cyber.gov.au/acsc/view-all-content/publications/defending-against-malicious-use-tor-network