### Bad history [![medium](https://img.shields.io/badge/medium-yellow.svg)]()
blabablalbalab

### Bad reputation [![medium](https://img.shields.io/badge/low-gray.svg)]()

[AlienVault OTX](https://otx.alienvault.com/pulse/58481f9c243a9568a1266e5c/related) terminology: IP addresses, that are used to perpetrate brute rorce attacks. For example, multiple attempts on SSH break-in from some IP address or even entire subnet.

### Sinkholed [![high](https://img.shields.io/badge/high-red.svg)]()

### Bad service [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Special base, which contains detection trails for various sites, which are not malicious themselves, but provide various services, tools, vx-collections etc., that can be be used to compromise target system.

### Bad WPAD [![medium](https://img.shields.io/badge/medium-yellow.svg)]()

Web Proxy Auto Discovery protocol (WPAD protocol) is designed to fetch a [`PAC-file` (Proxy Auto Config)](https://github.com/stamparm/maltrail/wiki/Trail-types#proxy-changer), which, in fact, is a JavaScript-scenario with description of the logic by which the browser will determine how to connect to the target URL. 

When making any request, the browser calls the `FindProxyForURL` function from the `PAC-file`, then passes the URL and the host there, and as a result expects to know which proxies to pass to this address through.

Initially WPAD fetches `PAC-script` by using DHCP-server option, then sends HTTP-request to `http://<address>/wpad.dat` to download it.

### TDS (e.g. BlackTDS or SutraTDS)
### Consonant threshold no such domain
### Entropy threshold no such domain
### Excessive no such domain
### IPinfo
### Known attacker
### Long domain
### Mass scanner
### Parked site
### Potential directory traversal
### Potential proxy probe
### Proxy
### Proxy changer

`PAC-file` (Proxy Auto Config), which, in fact, is a JavaScript-scenario with description of the logic by which the browser will determine how to connect to the target URL.

Works as a part of [Web Proxy Auto Discovery protocol](https://github.com/stamparm/maltrail/wiki/Trail-types#bad-wpad) .

### Pushbug

