Maltrail has three commands: `maltrail` for managing an installation, `maltrail-sensor` for the sensor and `server.py` for the server. An installed Maltrail starts the last two by itself, so on most days `maltrail` is the only one you need.

## maltrail

New in Maltrail 4.0. It does everything the **Settings** page of the dashboard does, and it works when the server does not run. Use it with `sudo` on an installed machine.

```
sudo maltrail setup                    print the link for creating the first admin
sudo maltrail settings                 every setting with its value
sudo maltrail set HTTP_PORT 8339       change one
sudo maltrail undo                     back to the settings before the last change
sudo maltrail trails update            update the trails now
sudo maltrail who evil.example         which devices contacted this name or address, and when
sudo maltrail test                     is anything detected?
sudo maltrail doctor                   check the installation
sudo maltrail help                     all commands
```

[The command line](https://github.com/stamparm/maltrail/blob/master/docs/command-line.md) explains all of them, and [All settings](https://github.com/stamparm/maltrail/blob/master/docs/settings.md) lists every setting.

Maltrail 3.x has no such command. Its settings are in `/etc/maltrail.conf`, under the same names.

## Maltrail sensor

The sensor reads the network traffic and compares it with the trails. An installed Maltrail runs it as a service, by hand it is `sudo maltrail-sensor`.

| Option | What it does |
| --- | --- |
| `-c CONFIG_FILE` | use this configuration file |
| `-r PCAP_FILE` | analyse a `.pcap` file instead of the network. Several files are separated with commas |
| `-q`, `--quiet` | no regular output |
| `--console` | print the events to the terminal |
| `--offline` | do not update the trails |
| `--debug` | print events and debug messages |
| `-T`, `--test-config` | check the settings, the trails and the permissions, then exit |
| `--timestamps SOURCE` | with `-r`: `pcap` (the default) uses the times in the file, `wallclock` the current time |

They can be combined. An example with a `.pcap` file is in [Miscellaneous](https://github.com/stamparm/maltrail/wiki/Miscellaneous#3-offline-analysis-of-pcap-files).

## Maltrail server

The server collects the events of the sensors and shows them in the dashboard. It is started with `python3 server.py` in `/opt/maltrail` and takes `-c CONFIG_FILE` too.
