This article explains how to read and interpretate Maltrail's verdicts on [Validin Threat Hunting and DNS Enrichment Platform](https://www.validin.com/).

Also, please, take a couple of minutes to learn [Maltrail detection nuances](https://github.com/stamparm/maltrail/wiki/Maltrail-detection-nuances) before reading current article.

- Example 1:

![image](https://github.com/stamparm/maltrail/assets/7167300/1fb253c4-ddd7-492f-8a41-77cfaa15a4ba)

This example is based on paragraph 1 [Maltrail detection nuances](https://github.com/stamparm/maltrail/wiki/Maltrail-detection-nuances).

How to read/interpretate: there are two detections in Maltrail: explicit for ```cdn.sovber.shop``` and for its parent domain ```sovber.shop``` .

In case of detection for ```cdn.``` subdomain is missed, hence one single for parent domain would be present:

![image](https://github.com/stamparm/maltrail/assets/7167300/54503fca-88cb-4d53-8742-0721e7afd1b3)

- Example 2:

Maltrail ```IP:port``` detection for various types of malware on one single IP:

![image](https://github.com/stamparm/maltrail/assets/7167300/cc9dc5cb-b212-45a2-ad82-a36a0c3d66b3)

- Example 3:

In case of ```http://``` detection Validin would display it as ```Scheme: http://```:

![image](https://github.com/stamparm/maltrail/assets/7167300/b2afffa8-cc86-4a0f-95ce-80b2db356f27)

- Example 4: This example shows how Validin Threat Hunting and DNS Enrichment Platform displays Maltrail full-path detections for legit compromised sites.

Let's see the [https://x.com/1ZRR4H/status/1797809897800687796](report). As one can see, there are legit compromised domains are listed. And detection just for domain is incorrect by default, because domain is not malicious itself. Full-path detection is the single way how to keep suchlike cases.

![image](https://github.com/stamparm/maltrail/assets/7167300/58aeb87f-bc13-4928-b6e9-0227d69c4b00)

Validin Threat Hunting and DNS Enrichment Platform uses ```Path``` sign to display respective Maltrail detections for legit compromised sites:

![GPSwtKOW0AA5DFC](https://github.com/stamparm/maltrail/assets/7167300/3c48c21a-d69b-40b5-9f0f-982776b95ea3)

How to read/interpretate: ```dsestimation.com``` domain is clean/legit domain, but path ```dsestimation.com/wp-content/uploads/2015/10/``` was in use by malware attack.