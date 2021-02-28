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

## 2. Tags. Creation, deletion, redaction and filtering

_Summary_: Tags mechanism allows users to define specific notes for trails to build personal filters on various detection recognision.

### Tag creation

_Preambule_: When creating a tag or set of tags, one should remember, that Maltrail tag mechanism supports Latin alphabet symbols and ```_``` sign only. Symbols of other alphabets and math-signs are ignored.

- To create a new tag or set of tags, do:

1) In Maltrail GUI swipte to ```tags``` column.
2) Press left-mouse button.
3) Put text you need.
4) Finish tag creation by clicking left-mouse button on some blank field.

- To create set of tags, do 1)-4) by number of tags you need for current trail: 

![](https://user-images.githubusercontent.com/7167300/109404506-723f1680-796f-11eb-94ca-853105f388e0.jpg)
### Tag deletion

To deletion a target tag, move mouse on it and press middle-mouse button/mouse-wheel.

### Tag redaction

Tag should be re-created only.

### Tags as Filters

User can filter Maltrail detection list with one or several tags by clicking on respective tag in series:

![](https://user-images.githubusercontent.com/7167300/109404270-1bd0d880-796d-11eb-92e1-dffec9d1876b.jpg)

Here user has clicked in series ```tag1```, ```tag2``` and ```tag_3``` respectively to build relevant filter for Maltrail detection list.