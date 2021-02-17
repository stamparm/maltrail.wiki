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

Non-existing domain name having an unusually high ratio of consonants, characteristics found in malicious (e.g. DGA) domains.

### Covenant [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Covenant is a .NET C&C framework, that aims to (ab)use offensive .NET tradecraft capabilities and serve as a collaborative command and control platform for red teamers. Network security analysts should investigate similar detections and determine if such frameworks are authorized to be run inside the organizational network.

References:

* https://github.com/cobbr/Covenant

### Entropy threshold no such domain [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Non-existing domain name having an unusually high entropy, characteristics found in malicious (e.g. DGA) domains.

### Excessive no such domain [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Non-existing domain name having an unusually high number of queries.

### IPinfo [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Special type of Internet services known to be (ab)used by malware for geolocating the infected victims.

References:

* https://www.sans.org/reading-room/whitepapers/malicious/random-ip-lookups-anything-38405

### Known attacker [![medium](https://img.shields.io/badge/low-gray.svg)]()

A number of organizations maintain reputation lists of IP addresses operated by known attackers, such as spammers, malware distributors, and botnets. This solution leverages the information in these reputation lists to help you block requests from malicious IP addresses.

References:

- https://docs.aws.amazon.com/solutions/latest/aws-waf-security-automations/capabilities.html

### Long domain [![medium](https://img.shields.io/badge/medium-yellow.svg)]()
### Mass scanner [![medium](https://img.shields.io/badge/low-gray.svg)]()
### Parking site [![medium](https://img.shields.io/badge/medium-yellow.svg)]()
### Potential data leakage [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of sensitive data leakage.

Data leakage is the unauthorized transmission of data from within an organization to an external destination or recipient.

References:

- https://www.forcepoint.com/cyber-edu/data-leakage

### Potential directory traversal [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection, that tracks attacker's attempt to read arbitrary files, that are stored outside the web root folder on the server, via web security vulnerabilities. See also [Config File Access](https://github.com/stamparm/maltrail/wiki/Trail-types#config-file-access-) chapter.

References:
- https://owasp.org/www-community/attacks/Path_Traversal

### Potential DNS changer [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts to substitute DNS-server settings in routers, vulnerable to [DNS Hijacking](https://en.wikipedia.org/wiki/DNS_hijacking) via HTTP-requests.

References:

- https://securelist.com/roaming-mantis-uses-dns-hijacking-to-infect-android-smartphones/85178/
- https://blog.netlab.360.com/70-different-types-of-home-routers-all-together-100000-are-being-hijacked-by-ghostdns-en/

### Potential infection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection, that tracks attempts of multiple simultaneous connections to target IP address(-es) via specific TCP ports, which were met in security reports on various malware infections via vulnerabilities in system service ports.

The most famous case was in April 2017, when ```Shadow Brokers``` hacker group released an SMB vulnerability named “EternalBlue,” a part of [Microsoft Security Bulletin MS17-010](https://docs.microsoft.com/en-us/security-updates/securitybulletins/2017/ms17-010) .

[WannaCry ransomware](https://github.com/stamparm/maltrail/blob/master/trails/static/malware/wannacry.txt) takes advantage of this vulnerability to compromise Windows machines, load malware, and propagate to other machines in a network. The attack uses SMB version 1 and TCP port 445 to propagate.

References:

- https://www.fireeye.com/blog/threat-research/2017/05/smb-exploited-wannacry-use-of-eternalblue.html

On the other hand ```potential infection``` detection can be as a result of running a port-scanning tool inside the LAN.

**Note:** Network security analysts should investigate such case to determine if such tool is authorized to run inside the LAN.

### Potential iot-malware download [![high](https://img.shields.io/badge/high-red.svg)]()

Heuristic detection, that detects attempts to download malicious files for Internet-of-Things (IOT) operation systems.

### Potential LDAP injection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of LDAP injection attacks.

_LDAP Injection_ is an attack used to exploit web-based applications that construct LDAP statements based on user input. When an application fails to properly sanitize user input, it’s possible to modify LDAP statements using a local proxy. This could result in the execution of arbitrary commands such as granting permissions to unauthorized queries, and content modification inside the LDAP tree. The same advanced exploitation techniques available in SQL Injection can be similarly applied in LDAP injection.

References:

- https://owasp.org/www-community/attacks/LDAP_Injection
- https://cheatsheetseries.owasp.org/cheatsheets/LDAP_Injection_Prevention_Cheat_Sheet.html

### Potential proxy probe [![medium](https://img.shields.io/badge/medium-yellow.svg)]()
### Proxy [![medium](https://img.shields.io/badge/medium-yellow.svg)]()
### Proxy changer [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

`PAC-file` (Proxy Auto Config) is a JavaScript-scenario with description of the logic by which the browser will determine how to connect to the target URL. Works as a part of [Web Proxy Auto Discovery protocol](https://github.com/stamparm/maltrail/wiki/Trail-types#bad-wpad-) .

### Potential PHP injection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of PHP injection attacks.

_PHP Object Injection_ is an application level vulnerability that could allow an attacker to perform different kinds of malicious attacks, such as Code Injection, SQL Injection, Path Traversal and Application Denial of Service, depending on the context. The vulnerability occurs when user-supplied input is not properly sanitized before being passed to the unserialize() PHP function. Since PHP allows object serialization, attackers could pass ad-hoc serialized strings to a vulnerable unserialize() call, resulting in an arbitrary PHP object(s) injection into the application scope.

References:

- https://owasp.org/www-community/vulnerabilities/PHP_Object_Injection

### Potential port scanning [![medium](https://img.shields.io/badge/low-gray.svg)]()

Heuristic detection that tracks attempts of port scanning execution.

Port scanning is one of the most popular forms of reconnaissance ahead of a hack, helping attackers determine which ports are most susceptible in a target system. Port scanning can lead to a network/system compromisation as a next step of attack.

References:

- https://www.datto.com/library/what-is-port-scanning
### Potential remote code execution [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of remote code execution attacks.

_Remote Code Evaluation (RCE)_ is a vulnerability, that can be exploited, if user input is injected into a File or a String and executed (evaluated) by the programming language's parser. Usually this behavior is not intended by the developer of the web application. A Remote Code Evaluation can lead to a full compromise of the vulnerable web application, web server or even entire target system. It is important to note that almost every programming language has code evaluation functions.

References:

- https://www.netsparker.com/blog/web-security/remote-code-evaluation-execution/

### Potential SQL injection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of SQL injection attacks.

A _SQL injection_ attack consists of insertion or “injection” of a SQL query via the input data from the client to the application. A successful SQL injection exploit can read sensitive data from the database, modify database data (Insert/Update/Delete), execute administration operations on the database (such as shutdown the DBMS), recover the content of a given file present on the DBMS file system and in some cases issue commands to the operating system. SQL injection attacks are a type of injection attack, in which SQL commands are injected into data-plane input in order to effect the execution of predefined SQL commands.

References:

- https://owasp.org/www-community/attacks/SQL_Injection
### Potential web scan [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of web scans execution.

Site scanning/probing is the initial phase of any attack on Web applications. During this phase, the attacker gathers information about the structure of the Web application (pages, parameters, etc.) and the supporting infrastructure (operating system, databases, etc.). Target Web sites are scanned for known vulnerabilities in infrastructure software (such as IIS) as well as unknown vulnerabilities in the custom code developed for the specific target application.

Reference:

- https://www.imperva.com/learn/application-security/site-scanning-probing/
### Potential XML injection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of XML attacks execution.

_XML Injection_ is an attack technique used to manipulate or compromise the logic of an XML application or service. The injection of unintended XML content and/or structures into an XML message can alter the intend logic of the application.

References:

- http://projects.webappsec.org/w/page/13247004/XML%20Injection
### Potential XSS injection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of XSS attack execution.

_Cross-Site Scripting (XSS)_ attacks are a type of injection, in which malicious scripts are injected into otherwise benign and trusted websites. XSS attacks occur when an attacker uses a web application to send malicious code, generally in the form of a browser side script, to a different end user. Flaws that allow these attacks to succeed are quite widespread and occur anywhere a web application uses input from a user within the output it generates without validating or encoding it.

An attacker can use XSS to send a malicious script to an unsuspecting user. The end user’s browser has no way to know that the script should not be trusted, and will execute the script. Because it thinks the script came from a trusted source, the malicious script can access any cookies, session tokens, or other sensitive information retained by the browser and used with that site. These scripts can even rewrite the content of the HTML page.

References:

- https://owasp.org/www-community/attacks/xss/
- https://owasp.org/www-community/Types_of_Cross-Site_Scripting

### Potential XXE injection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of XXE attacks execution.

An _XML External Entity (XXE)_ attack is a type of attack against an application that parses XML input. This attack occurs when XML input containing a reference to an external entity is processed by a weakly configured XML parser. This attack may lead to the disclosure of confidential data, denial of service, server side request forgery, port scanning from the perspective of the machine where the parser is located, and other system impacts.

References:

- https://owasp.org/www-community/vulnerabilities/XML_External_Entity_(XXE)_Processing

### Pushbug [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

### Python BYOB [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Python BYOB (Build Your Own Botnet) is an open-source project, that provides a library of packages and modules which provide a basic framework for security researchers and developers looking to roll-up their sleeves and get some hands-on experience defending networks against a simulated botnet roll-out with realistic droppers that will test the limits of security assets capacity to defend LAN.

**Note:** Network security analysts should investigate similar cases to determine if such framework is authorized to run inside the organizational network.

### Sinkholed [![high](https://img.shields.io/badge/high-red.svg)]()
### TDS (e.g. BlackTDS or SutraTDS) [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

### Tor exit node [![medium](https://img.shields.io/badge/medium-yellow.svg)]()