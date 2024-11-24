### APT unclassified [![high](https://img.shields.io/badge/high-red.svg)]()

A special class of trails, containing addresses known to be used for Advanced Persistent Threat (APT) attacks, where threat actor is currently unknown.

### Bad history [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Domains having a bad history because of known usage for malicious purposes in past.

### Bad reputation [![medium](https://img.shields.io/badge/low-gray.svg)]()

IP addresses that are known to be used for perpetrating brute force attacks, web attacks and any other form of unwanted behavior toward Internet exposed services.

### Bad service [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

A special class of trails, containing addresses for malicious web-pages which provide various services, tools, malware collections (etc.), that can be used to compromise the local system(s).

### Bad WPAD [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

_Web Proxy Autodiscovery Protocol (WPAD)_ is a system that allows computers to automatically discover Web proxy configurations inside the corporate environment. The *.company.example* domain is private to the organization's network and DNS lookups for *\*.company.example* domains are supposed to be answered by the organization's own DNS servers. If attackers are able to purchase the domain name *.company.example* they could put up a website at *wpad.company.example* and publish their own [PAC-file](#proxy-changer-) that tells browsers to use the attacker’s proxy server. Bad WPAD trails are used to detect related attempts from local networks toward one of such "bad" domains.

References:

* https://www.trendmicro.com/en_us/research/16/h/badwpad-doubtful-legacy-wpad-protocol.html
* https://nakedsecurity.sophos.com/2016/05/25/when-domain-names-attack-the-wpad-name-collision-vulnerability/

### Blockchain DNS [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Detect DNS query resolutions through decentralized blockchain name system web APIs. This same mechanism is known to be abused by various malware families.

References:

* https://pam2020.cs.uoregon.edu/files/slides/01_Leopard_ZhangrongHuang.pdf
* https://github.com/B-DNS/Resolver
* https://www.virustotal.com/gui/domain/bdns.im/relations

### Browser locker [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Malicious JavaScript that disrupts regular web-browser work, such as preventing tab switching, closing of tabs, playing uncomfortable sounds, etc.

### Config file access [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

A special case of [Potential directory traversal](#potential-directory-traversal-) heuristics, that detects attacker's attempts to read configuration files on the target system.

### Consonant threshold no such domain [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Contacted non-existing domain name having an unusually high ratio of consonants, characteristics found in malicious (e.g. DGA) domains.

### Domain shadowing [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Domain shadowing is a subcategory of DNS hijacking attack, where attackers attempt to stay unnoticed. Cybercriminals stealthily insert subdomains under the compromised domain name. Also they keep existing records to allow the normal operation of services (websites, email servers, etc) using the compromised domain. By ensuring the undisturbed operation of existing services, the criminals make the compromise inconspicuous to the domain owners and the cleanup of malicious entries unlikely. As a result, domain shadowing provides attackers access to virtually unlimited subdomains inheriting the compromised domain’s benign reputation.

References:

- https://unit42.paloaltonetworks.com/domain-shadowing/

### Entropy threshold no such domain [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Contacted non-existing domain name having an unusually high entropy, characteristics found in malicious (e.g. DGA) domains.

### Excessive no such domain [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Contacted non-existing domain name having an unusually high number of queries.

### Exploit kit [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

An _exploit kit_ (synonym: _exploit pack_) is a type of toolkit, that cybercriminals use to attack vulnerabilities in web client systems. Their most common purpose is the (unwilling) installation of malware or potentially unwanted software.

References:

- https://www.trendmicro.com/vinfo/us/security/definition/exploit-kit
- https://www.paloaltonetworks.com/cyberpedia/what-is-an-exploit-kit

### IPinfo [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

A special class of Internet services known to be (ab)used by malware for geolocating the infected victims.

References:

* https://www.sans.org/reading-room/whitepapers/malicious/random-ip-lookups-anything-38405

### Known attacker [![medium](https://img.shields.io/badge/low-gray.svg)]()

A number of organizations maintain reputation lists of IP addresses operated by known attackers, such as spammers, malware distributors, and botnets. Maltrail leverages this kind of information from multiple reputation lists to help you identify requests from such malicious IP addresses.

References:

- https://docs.aws.amazon.com/solutions/latest/aws-waf-security-automations/capabilities.html

### Long domain [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection, that tracks attempts of DNS query requests for long-named domains. This behavior could be an early sign of suspicious behavior, such as DNS tunneling, malware C&C communication, etc.

### Mass scanner [![medium](https://img.shields.io/badge/low-gray.svg)]()

_Mass scanners_ are special services for periodical scanning of various Internet resources. In the general case, they allow public access to the list of Internet exposed services, automatic checking service versions to known vulnerabilities, and identification of those that could be used for distributed denial of service attacks. It should be noted that such services usually have their own public web-pages, where organizations can apply for exclusion from the scanning process.

### Parking site [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Domain parking services offer a simple solution for domain owners to monetize their sites’ traffic through third-party advertisements. While domain parking might appear harmless at first glance, parked domains pose a significant threat, as they can redirect visitors to malicious or unwanted landing pages or turn entirely malicious at any point in time. Additionally, periodic visits to such domains could be a late sign of malware infection.

References: 

- https://unit42.paloaltonetworks.com/domain-parking/

### Port proxy [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

_Port proxing_ (synonyms: _port forwarding_, _port mapping_) is a technique used for allowing external devices access to computer services inside private networks. It does this by mapping an external (service) IP address and port to an internal IP address and port. Besides their legal usage, this type of service is very popular in usage by some specific types of malware.

References:

- https://stevessmarthomeguide.com/understanding-port-forwarding/

### Potential data leakage [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of sensitive data leakage, where unauthorized transmission of data occurs from within an organization to an external destination or recipient.

References:

- https://www.forcepoint.com/cyber-edu/data-leakage

### Potential directory traversal [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attacker's attempt to read arbitrary server files, stored outside the web root folder on the server, via (unknown) web security vulnerabilities. See also [Config File Access](#config-file-access-) chapter.

References:
- https://owasp.org/www-community/attacks/Path_Traversal

### Potential DNS changer [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts to substitute DNS-server settings in routers, vulnerable to [DNS Hijacking](https://en.wikipedia.org/wiki/DNS_hijacking) attacks via HTTP-requests.

See also [Rogue DNS](https://github.com/stamparm/maltrail/wiki/Trail-classes#rogue-dns-) description.

References:

- https://securelist.com/roaming-mantis-uses-dns-hijacking-to-infect-android-smartphones/85178/
- https://blog.netlab.360.com/70-different-types-of-home-routers-all-together-100000-are-being-hijacked-by-ghostdns-en/

### Potential infection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection, that tracks attempts of multiple simultaneous connections to target IP address(-es) via specific TCP ports, which were met in security reports on various malware (e.g. worm) infections, via vulnerabilities in system service ports.

The most famous case was in April 2017, when ```Shadow Brokers``` hacker group released an SMB vulnerability named “EternalBlue”, described in [Microsoft Security Bulletin MS17-010](https://docs.microsoft.com/en-us/security-updates/securitybulletins/2017/ms17-010).

References:

- https://www.fireeye.com/blog/threat-research/2017/05/smb-exploited-wannacry-use-of-eternalblue.html
- https://digital.nhs.uk/cyber-alerts/2017/cc-1411

### Potential iot-malware download [![high](https://img.shields.io/badge/high-red.svg)]()

Heuristic detection, that tracks attempts to download malicious files for Internet-of-Things (IOT) operation systems.

![image](https://github.com/stamparm/maltrail/assets/7167300/054a3f71-c8e2-42de-b045-015de1c08976)

References:

- https://twitter.com/500mk500/status/1260588201787494407


### Potential LDAP injection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of LDAP injection attacks.

_LDAP Injection_ is an attack used to exploit web-based applications that construct LDAP statements based on user input. When an application fails to properly sanitize user input, it’s possible to modify LDAP statements using a local proxy. This could result in the execution of arbitrary commands such as granting permissions to unauthorized queries, and content modification inside the LDAP tree. The same advanced exploitation techniques available in SQL Injection can be similarly applied in LDAP injection.

References:

- https://owasp.org/www-community/attacks/LDAP_Injection
- https://cheatsheetseries.owasp.org/cheatsheets/LDAP_Injection_Prevention_Cheat_Sheet.html

### Potential proxy probe [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks scanning attempts for finding open proxy servers.

### Proxy [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Detection of open proxy access, based on public lists of open proxy servers. An open proxy is that configured so that anyone can use it. Such proxy servers are widely used by spammers to send spam because the proxy hides the spammer's IP address from recipients.

References:

- https://www.pcmag.com/encyclopedia/term/open-proxy-server
- https://en.wikipedia.org/wiki/Open_proxy

### Potential PHP injection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of PHP injection attacks.

_PHP injection_ is the general term for attack types which consists of injecting arbitrary PHP code that should be executed by the vulnerable application. This type of attack exploits the poor handling of untrusted data.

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

_Remote Code Execution (RCE)_ is the general term for attack type which consists of injecting arbitrary OS code that should be executed by the vulnerable application. In case of success, it can lead to a full compromise of the vulnerable web application, web server, or even entire target system.

References:

- https://www.netsparker.com/blog/web-security/remote-code-evaluation-execution/

### Potential SQL injection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of SQL injection attacks.

_SQL injection_ attack consists of insertion or “injection” of a SQL query via the input data from the client to the application. A successful SQL injection exploitation can lead to compromise of sensitive data from the database, modification of database data, execution of administration operations on the database, etc.

References:

- https://owasp.org/www-community/attacks/SQL_Injection

### Potential SSTI injection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of SSTI injection attacks.

_Server-side template injection (SSTI)_ is when an attacker is able to use native template syntax to inject a malicious payload into a template, which is then executed server-side. Template engines are designed to generate web-pages by combining fixed templates with volatile data. Server-side template injection attacks can occur when user input is concatenated directly into a template, rather than passed in as data. This allows attackers to inject arbitrary template directives in order to manipulate the template engine, often enabling them to take complete control of the server.

References:

- https://portswigger.net/web-security/server-side-template-injection

### Potential web scan [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of web scanning attempts.

_Web scan_ represents the initial phase of an attack on web applications. During this phase, the attacker gathers information about the site's structure (pages, parameters, etc.) and the supporting infrastructure (operating system, databases, etc.) Additionally, target sites are scanned for known vulnerabilities in infrastructure software based on gathered information.

References:

- https://www.imperva.com/learn/application-security/site-scanning-probing/

### Potential XML injection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of XML attack execution.

_XML Injection_ is an attack technique used to manipulate or compromise the logic of an XML application or service. The injection of unintended XML content and/or structures into an XML message can alter the intended logic of the application.

References:

- http://projects.webappsec.org/w/page/13247004/XML%20Injection

### Potential XSS injection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of XSS attack execution.

_Cross-Site Scripting (XSS)_ attacks are a type of injection, in which malicious scripts are injected into otherwise benign and trusted websites. XSS attacks occur when an attacker uses a web application to send malicious code, generally in the form of a browser-side script, to a different end-user. A successful attack can lead to session hijacking, execution of arbitrary actions without the user's knowledge and/or stealing of any other sensitive information retained from the browser.

References:

- https://owasp.org/www-community/attacks/xss/
- https://owasp.org/www-community/Types_of_Cross-Site_Scripting

### Potential XXE injection [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Heuristic detection that tracks attempts of XXE attacks execution.

_XML External Entity (XXE)_ attack is a type of attack against an application that parses XML input. This attack occurs when XML input containing a reference to an external entity is processed by a weakly configured XML parser. This attack may lead to the disclosure of confidential data, denial of service, server-side request forgery, port scanning from the perspective of the machine where the parser is located, and other system impacts.

References:

- https://owasp.org/www-community/vulnerabilities/XML_External_Entity_(XXE)_Processing

### Rogue DNS [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Detection of requests to attacker's DNS server infrastructure, imposed through the compromised network configuration (e.g. via DNS-Hijacking), redirecting regular user's network traffic to malicious sites.

See also [Potential DNS Changer](https://github.com/stamparm/maltrail/wiki/Trail-classes#potential-dns-changer-) description.

References:

- https://en.wikipedia.org/wiki/DNS_hijacking

### SDrop [![high](https://img.shields.io/badge/high-red.svg)]()

Generic detection (SDrop ==> script dropper) for cases, when downloaded script payload drops another malicious file(-s) from its body.

### SLoad [![high](https://img.shields.io/badge/high-red.svg)]()

Generic detection (SLoad ==> script loader) for cases, when script payload is downloaded from some resource (compromised legit site or explcit malcious site). Initially, due to [Malpedia](https://malpedia.caad.fkie.fraunhofer.de/details/ps1.sload) information, "_sLoad is a PowerShell downloader that most frequently delivers Ramnit banker and includes noteworthy reconnaissance features. The malware gathers information about the infected system including a list of running processes, the presence of Outlook, and the presence of Citrix-related files. sLoad can also take screenshots and check the DNS cache for specific domains (e.g., targeted banks), as well as load external binaries._". But later '**sload**' verdict got more generic meaning: any script downloader, which delivers any malicious payload. Maltrail uses generic maeaning for '**sload**' verdict.

### Sinkhole [![high](https://img.shields.io/badge/high-red.svg)]()

_Sinkhole_ is a name for a server used by anti-malware researchers to collect information about a botnet. It masquerades as one of the C2 (command-and-control) servers in the botnet so that DNS requests (from compromised computers in the botnet) for the related domain are re-directed to the sinkhole, where they can be further analyzed by researchers.

References:

- https://encyclopedia.kaspersky.com/glossary/sinkhole/

### Spamtool (e.g. Alexus or XSender) [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Sofware toolkit or online service that is used to massively send email spam or messages to social media sites.

### TDS (e.g. BlackTDS, ParrotTDS or SutraTDS) [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

TDS (Traffic Direction System) is a specialized system used for directing victim's traffic to cash in on referrals. Problem is that those systems are often abused for malicious purposes, such as redirecting users to exploit kits (EK) or drive-by download sites.

References:

- https://www.trendmicro.es/media/misc/malware-distribution-tools-research-paper-en.pdf

### Tor exit node [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

The Tor network provides adversaries with a multitude of source locations from which to conduct malicious activities against targets. By ensuring that different Tor exit nodes are used, adversaries are able to make it more difficult for defenders to correlate activities, block malicious attempts and make attribution more difficult. Maltrail detects related connection attempts based on the public Tor exit/relay list.

References:

- https://www.cyber.gov.au/acsc/view-all-content/publications/defending-against-malicious-use-tor-network