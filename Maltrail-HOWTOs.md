## 1. Setting up centralized update-server for multi-sensor Maltrail installation

_Given:_ One system with installed Maltrail server and couple of client machines with Maltrail sensor to be run.

- Maltrail server is intalled on machine with IP ```192.168.10.1```.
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