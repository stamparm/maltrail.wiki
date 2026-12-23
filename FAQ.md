**Q1**: What is Maltrail all about?

- **A1**: Maltrail is a malicious traffic detection system, utilizing publicly available (black)lists containing malicious and/or generally suspicious trails, along with static trails compiled from various AV reports and custom user-defined lists.



**Q2**: Can I freely use Maltrail in my infrastructure?

- **A2**: Certainly. You can freely use Maltrail in your infrastructure. It is released under [MIT-license](https://github.com/stamparm/maltrail/blob/master/LICENSE).



**Q3**: Can Maltrail be used along with other IDS/IPS solutions?

- **A3**: Yes. Maltrail can be used without any conflicts with any known IDS/IPS solutions, including open-source ones. Maltrail has its own approach to malicious network traffic detection, which can either be used as a dedicated or complementary solution to other IDS/IPS solutions.



**Q4**: What OS does Maltrail support?

- **A4**: Linux, on both x86 and ARM (a Raspberry Pi is enough for a home network), FreeBSD and macOS with the installer script, and Windows for the sensor. There is a Docker image too. See [Installation](https://github.com/stamparm/maltrail#installation).



**Q5**: Can Maltrail be integrated into other solutions?

- **A5**: Yes. An updated list of products, which use Maltrail, can be found on [Maltrail Third-party Integrations](https://github.com/stamparm/maltrail#third-party-integrations) page.



**Q6**: I have discovered a vulnerability in Maltrail code. How can I report about it?

- **A6**: Meet the action algorithm in [Reporting Maltrail Security Vulnerability](https://github.com/stamparm/maltrail/security/policy) description.



**Q7**: I still use a Maltrail with `sensor.py` and see errors about `pcapy`. How can I fix it?

- **A7**: Upgrade. Since version 3.0 the sensor is a single program that needs neither Python nor `pcapy`. Run the [installer](https://github.com/stamparm/maltrail#installation) again, your events and settings stay.



**Q8**: There are no events. Does my Maltrail work?

- **A8**: Run `sudo maltrail test`, or press **Test detection** in the **Sensors** window of the dashboard (Maltrail 4.0). It asks for a harmless name that is on the list of trails and waits for its event. When nothing arrives it says why. `sudo maltrail doctor` checks the rest of the installation.



**Q9**: I forgot my password. What now?

- **A9**: On the machine Maltrail runs on, `sudo maltrail user password NAME` sets a new one (Maltrail 4.0). More such cases are in [I locked myself out](https://github.com/stamparm/maltrail/blob/master/docs/command-line.md#i-locked-myself-out).
