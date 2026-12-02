# Local Network Control

> Latest implementation: firmware release 261026
>
> | Product | Firmware version |
> |---------|:---:|
> | iQ3 | 10.90 |
> | iQ3 2.0 / iQ3 2.1 | 10.51 |

There is a HTTP server running on the Tailwind iQ3 Garage Door Opener so we can send HTTP requests to the specific URLs to write or send commands or read the status from the HTTP server.(Currently, local network control is under beta test stage. More security features would be involved in later versions.)


In order to get it work, we need the following steps: <br>
1.Find devices in the local network <br>
2.Read device basic information.(Model ID, FW version )
3. Read device status or send control commands to the device.


## 1. Find devices in local network

In the current solution, we can use mDNS to search for local devices.<br>
<img src="_static/_http_tcp.jpg" width="30%" />

#### a. We will find TW-WebServer service under _http._tcp services.
We can also find the information about the device.

mDNS TXT Record:
| Key | Example | Brief |
|-------|:---:|-----------|
| vendor | tailwind | Company name |
| HW ver | V1.3 | Hardware version |
| SW ver | 10.51 | Firmware version |
| FW ver | 10.51 | Firmware version, same value as "SW ver" (iQ3 2.0 / iQ3 2.1 only) |
| device_id | _30_ae_a4_80_18_80_ | Device ID |
| Homekit | 1 | 1: support HomeKit 0: no HomeKit |
| product | iQ3 | Product model type: "iQ3", "iQ3 2.0" or "iQ3 2.1" |



#### b. we can also use this command in terminal

```
dns-sd -Z
_http._tcp                                      PTR     TW-WebServer._http._tcp
TW-WebServer._http._tcp                         SRV     0 0 80 tailwind-30aea4801880.local. ; Replace with unicast FQDN of target host
TW-WebServer._http._tcp                         TXT     "device_id=_30_ae_a4_80_18_80_" "Homekit=0" "SW ver=9.95" "HW ver=V1.0" "vendor=tailwind"
dns-sd -G v4 tailwind-30aea4801880.local
DATE: ---Sat 15 May 2021---
11:35:27.080  ...STARTING...
Timestamp     A/R    Flags if Hostname                               Address                                   TTL
11:35:27.294  Add        2  4 tailwind-30aea4801880.local.           192.168.3.7                               120
```

#### c. The device URL is pre-defined with device ID.


<img src="_static/app_dev_id.jpg" width="30%" />

We can find the device IP address and MAC in the Tailwind App, then build the device address like this:<br>
MAC: 30:ae:a4:80:18:80 <br>
Device Address in local network: tailwind-30aea4801880.local <br>
IP Address: 192.168.3.7

Examples:
| MAC | dev_id | mDNS address | 
|-------|:---:|-----------|
| AA:BB:CC:DD:EE:FF | \_aa_bb_cc_dd_ee_ff_ | tailwind-aabbccddeeff.local
| AA:0B:0C:D0:E0:F0 | \_aa_b_c_d0_e0_f0_ | tailwind-aa0b0cd0e0f0.local |
| 0A:BB:CC:0D:EE:DD | \_a_bb_cc_d_ee_dd_ | tailwind-0abbcc0deedd.local |

After this step, we will get the device address in 2 style:<br>
IP Address, e.g. 192.168.3.7 (this might be faster, but the IP address could also change) <br>
Local link domain, e.g. tailwind-xxxxxxxxxxxx.local

## 2. TOKEN

> In the latest version of device firmware(v9.96 and above), we've added a Token in the local control interface for security reasons. 

The TOKEN is a 6-digit string(local control key) generated via the Tailwind server


Steps to find and update Local Control Key:     
a.Login on Tailwind Web dashboard (web.gotailwind.com) <br>
b.Find the Local Control Key page and get the code. <br>
c. If the key is leaked, you may create a new one.(make sure device is online when generating a new password) <br>

<img src="_static/passcode.jpg" width="50%" />

<br>
After getting the KEY, we need to put the key into the HTTP request Header.

Take curl as example, <br>
curl http://tailwind-30aea4801880.local/status -H "TOKEN:869769"

The raw content of the request would be like this, a TOKEN filed will be added into   Request Headers. <br>

<img src="_static/http_raw.jpg" width="30%" />


## 3.JSON Command Format(supported since v9.96 firmware)

### 3.1 Read Device Status (For all kinds of devices)

| Brief | Get device status, this is a general command for different types of devices. | 
|-------|:---|
| HTTP URL | http://tailwind-30aea4801880.local/json |
| HTTP Method | POST | 
| JSON Data |     {<br>  "version": "0.1",<br>"data": {<br>"type": "get",<br>"name": "dev_st"<br>}<br>} |
| Response | iQ3 device response: <br> {"result": "OK","product": "iQ3","dev_id": "_30_ae_a4_80_18_80_","proto_ver": "0.1","door_num": 3,"night_mode_en": 0,"fw_ver": "10.90","led_brightness": 10,"seq_num": 12,"router_rssi": -31,"server_monitor": true,"data": {"door1": {"index": 0,"status": "open","lockup": 0,"disabled": 0},"door2": {"index": 1,"status": "close","lockup": 0,"disabled": 0},"door3": {"index": 2,"status": "close","lockup": 0,"disabled": 0}}} <br><br>iQ3 2.0 / iQ3 2.1 device response: <br> {"result": "OK","product": "iQ3 2.1","dev_id": "_30_ae_a4_80_18_80_","proto_ver": "0.1","door_num": 3,"night_mode_en": 0,"fw_ver": "10.51","led_brightness": 10,"seq_num": 12,"light_st": 1,"router_rssi": -31,"server_monitor": true,"data": {"door1": {"index": 0,"status": "open","lockup": 0,"disabled": 0,"obst": 0},"door2": {"index": 1,"status": "close","lockup": 0,"disabled": 0,"obst": 0},"door3": {"index": 2,"status": "close","lockup": 0,"disabled": 0,"obst": 0}}} <br><br>Light device response:<br>{"result": "OK","product": "light","dev_id": "_30_ae_a4_80_18_80_","proto_ver": "0.1","pwm_channel": 1,"fw_ver": "9.03","data": {"mode":"auto","light": {"power": 29,"frequency": 5000 },"radar": {"distance": 15,"lux": 1000,"delay": 300}}}<br><br>Fail: <br>{"result": "Fail","info":"xxxxxx"} <br>|
| Device Action | Return current device status in JSON format.|
|CURL example | curl http://tailwind-30aea4801880.local/json -d '{"version": "0.1", "data": {"type": "get", "name": "dev_st"}}' -H "TOKEN:869769" |

| Key | Value | Example | Brief |
| --  | ---   | ---     | ---   |
| version | string | "0.1" | JSON protocol version number, 0.1 for current version, reserved for future usage |
| data | JSON object | | |
| type | string | "get" | get: read <br> set: write <br> |
| name | string | "dev_st" | Read device status |

Fields of the iQ3 device response:

| Key | Value | Example | Brief |
| --  | ---   | ---     | ---   |
| result | string | "OK" | "OK" or "Fail". When it is "Fail", the reason is given in "info". |
| product | string | "iQ3" | Product model: "iQ3", "iQ3 2.0" or "iQ3 2.1" |
| dev_id | string | "\_30_ae_a4_80_18_80_" | Device ID |
| proto_ver | string | "0.1" | JSON protocol version of the device |
| door_num | integer | 3 | Number of doors configured on the device |
| night_mode_en | integer | 0 | 1: night mode enabled<br>0: night mode disabled |
| fw_ver | string | "10.51" | Firmware version |
| led_brightness | integer | 10 | Brightness of the status LED, ranges from 0 to 100 |
| seq_num | integer | 12 | Sequence number, increased by 1 for every status response or notification the device builds. It restarts from 0 after a reboot. |
| light_st | integer | 1 | State of the garage door opener light (iQ3 2.0 / iQ3 2.1 only).<br>1: on<br>0: off<br>-1: unknown, or the door protocol has no light control (see 3.9) |
| router_rssi | integer | -31 | RSSI of the Wi-Fi connection |
| server_monitor | bool | true | Server connection monitoring enabled or disabled (see 3.8) |
| data | JSON object | | One "doorN" object for each configured door |
| index | integer | 0 | Door index, the same value as door_idx used in commands |
| status | string | "open" | "open" or "close" |
| lockup | integer | 0 | iQ3: 1 means the door is locked out after failed operations, it can not be controlled until it is operated manually or the device is rebooted.<br>iQ3 2.0 / iQ3 2.1: 1 means the opener is locked (Security+ 2.0 lock). |
| disabled | integer | 0 | 1: door is disabled, commands for this door are ignored<br>0: door is enabled |
| obst | integer | 0 | 1: obstruction detected<br>0: no obstruction<br>(iQ3 2.0 / iQ3 2.1 only, only reported for door 1) |

> Note: if the device has been disabled by Tailwind, it does not report door status. The response is: <br> {"result": "Fail", "info": "This device has been disabled. Contact Tailwind support for details."}


### 3.2 Set Status Report URL (For all kinds of devices)

When device status changes, it can send a report or notification to an HTTP or UDP server in the local network.(Check 3.1 for the status report data format)<br>
Use this API to set the notification URL.(HTTPS not supported yet.)

| Brief | Set Door Status Report Address|
| -- | :-- |
| HTTP URL | http://tailwind-30aea4801880.local/json |  
| HTTP Method | POST |
| JSON Data | {<br>"product": "iQ3",<br>"version": "0.1",<br>"data": {<br>"type": "set",<br>"name": "notify_url",<br>"value": {<br>"url": "http://192.168.1.1:8888/report",<br>"proto": "http",<br>"enable": 1<br>}<br>}<br>}<br>|
| Response | {"result": "OK"}<br><br>{"result": "Fail", "info": "xxxxxx"}<br> |
| Device Action | Set how the device should report door status when door status changed.
HTTP server and UDP server can either be supported now.|
| CURL example |HTTP:<br>curl http://tailwind-30aea4801880.local/json -d '{"product": "iQ3", "version": "0.1", "data": {"type": "set", "name": "notify_url", "value": {"enable": 1,"proto":"http", "url":"http://192.168.3.61:8888/test"}}}' -H "TOKEN:869769"<br><br>UDP:<br>curl http://tailwind-30aea4801880.local/json -d '{"product": "iQ3", "version": "0.1", "data": {"type": "set", "name": "notify_url", "value": {"enable": 1,"proto":"udp", "url":"192.168.3.61:8888"}}}' -H "TOKEN:869769"<br>|

| Key | Value | Example | Brief |
| --  | ---   | ---     | ---   |
| product | string | "iQ3" | iQ3:Garage door opener device <br>Light: Light Controller device <br>|
| version | string | "0.1" | JSON protocol version number, 0.1 for current version, reserved for future usage |
| data | JSON object | | |
| type | string | "set" | get: read <br> set: write <br> |
| name | string | "notify_url" | Set device notification method |
| value | JSON object | | |
| url | string | HTTP:<br>"http://192.168.1.1:8888/report" <br>or<br>UDP:<br>"192.168.1.1:6888"| UDP or HTTP URL for device to report its status. The length should be less than 200 bytes.|
| proto | string | "http" or "udp" | http: send status report in HTTP<br>udp: send status report in UDP<br>|
|enable | integer | 1 | 1: enable status report<br>0: disable status report<br>|

The payload of a device notification message would like this:<br>
The JSON object with key named 'notify' is the notification event, it indicates which door's status has changed.<br>
Others are the current status of the device, in the same format as the response of 3.1.<br><br>

{"result": "OK","product": "iQ3 2.1","dev_id": "_30_ae_a4_80_18_80_","proto_ver": "0.1","door_num": 3,"night_mode_en": 1,"fw_ver": "10.51","led_brightness": 10,"seq_num": 13,"light_st": 1,"router_rssi": -31,"server_monitor": true,"data": {"door1": {"index": 0,"status": "close","lockup": 0,"disabled": 0,"obst": 0}
,"door2": {"index": 1,"status": "open","lockup": 0,"disabled": 0,"obst": 0}
,"door3": {"index": 2,"status": "close","lockup": 0,"disabled": 0,"obst": 0}
},<br><font size="4" color="red">"notify": {"door_idx": 1,"event": "open"}</font>
}

Currently supported events are: 
| Event | Description | Supported by |
|-------|:---|:---|
| open | Door opened | All |
| close | Door closed | All |
| partial | Door partially opened (open command with partial_time) | All |
| lock | Door lockup | All |
| enable | Door enabled | All |
| disable | Door disabled | All |
| reboot | Device rebooted after receiving a reboot command| All |
| light_on | Garage door opener light turned on | iQ3 2.0 / iQ3 2.1 |
| light_off | Garage door opener light turned off | iQ3 2.0 / iQ3 2.1 |
| obstructed | Obstruction detected on door 1 | iQ3 2.0 / iQ3 2.1 |
| obstruction_cleared | Obstruction on door 1 has been cleared | iQ3 2.0 / iQ3 2.1 |

> Note: door_idx in the 'notify' object is the 0-based door index (0: door 1, 1: door 2, 2: door 3). The 'reboot', 'light_on' and 'light_off' events are not related to a specific door, so there is no door_idx in the 'notify' object, e.g. "notify": {"event": "light_on"}

> Note: if the device has been disabled by Tailwind, no notification is sent.


### 3.3 Open or Close Door Command (For iQ3 devices, supported since v9.96)

| Brief | Open / Close Door Command | 
|-------|:---|
| HTTP URL | http://tailwind-30aea4801880.local/json |
| HTTP Method | POST | 
| JSON Data| {<br>"product": "iQ3",<br>"version": "0.1",<br>"data": {<br>"type": "set",<br>"name": "door_op",<br>"value": {<br>"door_idx": 1,<br>"cmd": "open"<br>}<br>}<br>}<br> |
|Response| {"result": "OK"} <br>{"result": "Fail","info":"xxxxxx"}<br>|
| Device Action| For open/close door command, if door is currently closed/open, trigger the door opener to open/close the door. If the door is already in the requested state, the device replies OK and does nothing.|
| CURL example| open door: <br> curl http://tailwind-30aea4801880.local/json -d '{"product": "iQ3", "version": "0.1", "data": {"type": "set", "name": "door_op","value":{"door_idx":1, "cmd":"open"}}}' -H "TOKEN:869769"<br><br> close door: <br> curl http://tailwind-30aea4801880.local/json -d '{"product": "iQ3", "version": "0.1", "data": {"type": "set", "name": "door_op","value":{"door_idx":1, "cmd":"close"}}}' -H "TOKEN:869769"<br><br> partial open door: <br> curl http://tailwind-30aea4801880.local/json -d '{"product": "iQ3", "version": "0.1", "data": {"type": "set", "name": "door_op","value":{"door_idx":1, "cmd":"open", "partial_time": 15000}}}' -H "TOKEN:869769"<br>|

| Key | Value | Example | Brief |
| --  | ---   | ---     | ---   |
| product | string | "iQ3" | iQ3:Garage door opener device <br>Light: Light Controller device <br>|
| version | string | "0.1" | JSON protocol version number, 0.1 for current version, reserved for future usage |
| data | JSON object | | |
| type | string | "set" | get: read <br> set: write <br> |
| name | string | "door_op" | Door Open/Close Operation |
| value | JSON object | | |
| door_idx | integer | 1 |0: door 1<br>1: door 2<br>2: door 3<br>|
| cmd | string | "open" | "open": open door<br>"close": close door<br>"disable": disable the door, it ignores all commands until it is enabled again<br>"enable": enable the door<br>"toggle": trigger the door opener once, no matter what the current door status is (iQ3 2.0 / iQ3 2.1 only)<br>|
|partial_time| integer|15000|optional. Door partial open time (ms). Only work with open door command.|

Error responses of this command:

| Response | Reason |
|-------|:---|
| {"result": "Fail", "info": "invalid door_idx"} | door_idx is out of range, or the door is not configured on this device |
| {"result": "Fail", "info": "unsupported cmd"} | cmd is not one of the values listed above |
| {"result": "Fail", "info": "door_idx key missing"} <br> {"result": "Fail", "info": "cmd key missing"} | A required key is missing |
| {"result": "Fail", "info": "This device has been disabled. Contact Tailwind support for details."} | The device has been disabled by Tailwind, all door operations are rejected |

> Note: if door status changed due to the command, a FCM notification will be sent to the phone app with the following format: <br><br> Local Network Control opened/closed xxx(Device Name) yyy(Door Name) on ddd(Date) at ttt(Time)

### 3.4 Set Status LED Brightness(For iQ3 device, supported since 9.96)

> Now we can set the brightness of Green status LED that indicates the device is online.

| Brief | Set Door Status LED Brightness | 
|-------|:---|
| HTTP URL | http://tailwind-30aea4801880.local/json |
| HTTP Method | POST | 
| JSON Data|     {<br>"product": "iQ3",<br>"version": "0.1",<br>"data": {<br>"type": "set",<br>"name": "status_led",<br>"value": {<br>"brightness": 100<br>}<br>}<br>}<br>|
|Response|{"result": "OK"}<br>{"result": "Fail", "info": "xxxxxx"}|
|Device Action|Device will set the Green LED brightness after it gets online successfully.|
|CURL example| curl http://tailwind-30aea4801880.local/json -d '{"product": "iQ3", "version": "0.1", "data": {"type": "set", "name": "status_led", "value": {"brightness": 100}}}' -H "TOKEN:869769"|


| Key | Value | Example | Brief |
| --  | ---   | ---     | ---   |
| product | string | "iQ3" | iQ3:Garage door opener device <br>Light: Light Controller device <br>|
| version | string | "0.1" | JSON protocol version number, 0.1 for current version, reserved for future usage |
| data | JSON object | | |
| type | string | "set" | get: read <br> set: write <br> |
| name | string | "status_led" | Set status LED brightness |
| value | JSON object | | |
| brightness | integer | 100 | Brightness of the Green LED.ranges from 0 to 100.|

### 3.5 Set Light Parameters (For Light device)

> Use this to set different parameters of a Light Controller device.


| Brief | Configure a Light Controller Device | 
|-------|:---|
| HTTP URL | http://tailwind-30aea4801880.local/json |
| HTTP Method | POST | 
| JSON Data|   {<br>"product":"light",<br>"version":"0.1",<br> "data":{<br>"type":"set",<br>"name":"dev_op",<br>"value":{<br>"power":50,<br>"delay":300,<br>"lux":1000,<br>"distance":15,<br>"mode":"auto"<br>}<br>}<br>}|
|Response|{"result": "OK"}<br>{"result": "Fail", "info": "xxxxxx"}|
|Device Action|Device will parse each give parameters and apply those given parameters.|
|CURL example| curl http://tailwind-30aea4801880.local/json -d '{"product":"light","version":"0.1", "data":{"type":"set","name":"dev_op","value":{"power":50,"delay":300,"lux":1000,"distance":15,"mode":"auto"}}}' -H "TOKEN:869769"<br><br>curl http://tailwind-30aea4801880.local/json -d '{"product":"light","version":"0.1", "data":{"type":"set","name":"dev_op","value":{"power":50, "mode":"manual"}}}' -H "TOKEN:869769"|


| Key | Value | Example | Brief |
| --  | ---   | ---     | ---   |
| product | string | "light" | light: Light Controller device <br>|
| version | string | "0.1" | JSON protocol version number, 0.1 for current version, reserved for future usage |
| data | JSON object | | |
| type | string | "set" | get: read <br> set: write <br> |
| name | string | "dev_op" | Set Light Controller Parameters |
| value | JSON object | | |
| power | integer | 50 | Set brightness of the Lightranges from 0 to 100.(optional).|
| delay | integer | 300 | when motion detected, how long the light would be kept on, count in seconds.(0-65535)(optional)|
| lux | integer | 1000 | when the ambient light is weaker than this level, radar sensor starts to work. ( 0 ~ 65535 Lux)(optional)|
|distance | integer | 15 | sensitivity level of the radar sensor, ranges from 0 to 15)(optional)|
|mode|string|"auto"|"manual": user sets light brightness, the light stays with the brightness no matter how the radar sensor reads.<br><br>"auto": user sets radar sensor parameters, the light will be controlled by the radar sensor signal(optional)|



### 3.6 Identify device (supported since v10.10 firmware)

> Use this to identify an iQ3 device. The selected device would blink the white light three times.


| Brief | To identify a Device | 
|-------|:---|
| HTTP URL | http://tailwind-30aea4801880.local/json |
| HTTP Method | POST | 
| JSON Data|       {<br>"product": "iQ3",<br>"version": "0.2",<br>"data": {<br>"type": "set",<br>"name": "identify"<br>}<br>}|
|Response|{"result": "OK"}<br>{"result": "Fail", "info": "xxxxxx"}|
|Device Action|Device will blink the white led three times.|
|CURL example| curl http://tailwind-30aea4801880.local/json -d '{"product": "iQ3", "version": "0.2", "data": {"type": "set", "name": "identify"}}' -H "TOKEN:869769"|


| Key | Value | Example | Brief |
| --  | ---   | ---     | ---   |
| product | string | "iQ3" | iQ3:Garage door opener device <br>Light: Light Controller device <br>|
| version | string | "0.2" | JSON protocol version number, 0.2 for current version, reserved for future usage |
| data | JSON object | | |
| type | string | "set" | get: read <br> set: write <br> |
| name | string | "identify" | To identify the device |

### 3.7 Reboot device (supported since v10.10 firmware)

> Use this to reboot an iQ3 device. 


| Brief | To reboot a Device | 
|-------|:---|
| HTTP URL | http://tailwind-30aea4801880.local/json |
| HTTP Method | POST | 
| JSON Data|       {<br>"product": "iQ3",<br>"version": "0.2",<br>"data": {<br>"type": "set",<br>"name": "reboot"<br>}<br>}|
|Response|{"result": "OK"}<br>{"result": "Fail", "info": "xxxxxx"}|
|Device Action|Device will reboot in about 2 seconds.|
|CURL example| curl http://tailwind-30aea4801880.local/json -d '{"product": "iQ3", "version": "0.2", "data": {"type": "set", "name": "reboot"}}' -H "TOKEN:869769"|


| Key | Value | Example | Brief |
| --  | ---   | ---     | ---   |
| product | string | "iQ3" | iQ3:Garage door opener device <br>Light: Light Controller device <br>|
| version | string | "0.2" | JSON protocol version number, 0.2 for current version, reserved for future usage |
| data | JSON object | | |
| type | string | "set" | get: read <br> set: write <br> |
| name | string | "reboot" | To reboot the device |


### 3.8 Disable server connection monitoring (supported since v10.61 firmware)

> Use this to enable or disable server connection monitoring task on an iQ3 device. 

> For most cases with internet access, the device would connect to MQTT server to keep remote services available. Sometimes unexpected errors might occur with the internet, which could cause the device lose connection with MQTT server, the device would try to cure the connection by rebooting itself automatically. 
    
> If users want to use iQ3 in a local network without internet access, this API can be use to disable the server connection monitoring feature, so the device would never reboot itself even if there is no internet access.

| Brief | Enable or disable server connection monitoring | 
|-------|:---|
| HTTP URL | http://tailwind-30aea4801880.local/json |
| HTTP Method | POST | 
| JSON Data|       {<br>"product": "iQ3",<br>"version": "0.2",<br>"data": {<br>"type": "set",<br>"name": "server_monitor",<br>"value": {<br>"enable": true<br>}<br>}<br>}|
|Response|{"result": "OK"}<br>{"result": "Fail", "info": "xxxxxx"}|
|Device Action|Enable or disable server connection monitoring on device|
|CURL example| curl http://tailwind-30aea4801880.local/json -d '{"product": "iQ3", "version": "0.2", "data": {"type": "set", "name": "server_monitor", "value": {"enable": true}}}' -H "TOKEN:869769"|


| Key | Value | Example | Brief |
| --  | ---   | ---     | ---   |
| product | string | "iQ3" | iQ3:Garage door opener device <br>Light: Light Controller device <br>|
| version | string | "0.2" | JSON protocol version number, 0.2 for current version, reserved for future usage |
| data | JSON object | | |
| type | string | "set" | get: read <br> set: write <br> |
| name | string | "server_monitor" | Enable or disable server connection monitoring |
| value | JSON object | | |
| enable | bool | true (or false) | enable (or disable) server connection monitoring.|


### 3.9 Garage Door Opener Light Control (For iQ3 2.0 / iQ3 2.1 devices, supported since v10.51 firmware)

> Use this to turn the light of the garage door opener on or off. It only works when the door opener is connected with the Security+ 1.0 or Security+ 2.0 protocol. Other door protocols (e.g. dry contact) have no channel to the opener light, the device replies with a "Fail" result.

| Brief | Garage Door Opener Light On / Off / Toggle | 
|-------|:---|
| HTTP URL | http://tailwind-30aea4801880.local/json |
| HTTP Method | POST | 
| JSON Data|       {<br>"product": "iQ3",<br>"version": "0.1",<br>"data": {<br>"type": "set",<br>"name": "light_op",<br>"value": {<br>"cmd": "on"<br>}<br>}<br>}|
|Response|{"result": "OK", "light_st": 0}<br>{"result": "Fail", "info": "xxxxxx"}|
|Device Action|Send the light command to the garage door opener.|
|CURL example| light on: <br> curl http://tailwind-30aea4801880.local/json -d '{"product": "iQ3", "version": "0.1", "data": {"type": "set", "name": "light_op", "value": {"cmd": "on"}}}' -H "TOKEN:869769"<br><br> light off: <br> curl http://tailwind-30aea4801880.local/json -d '{"product": "iQ3", "version": "0.1", "data": {"type": "set", "name": "light_op", "value": {"cmd": "off"}}}' -H "TOKEN:869769"<br><br> toggle light: <br> curl http://tailwind-30aea4801880.local/json -d '{"product": "iQ3", "version": "0.1", "data": {"type": "set", "name": "light_op", "value": {"cmd": "toggle"}}}' -H "TOKEN:869769"|


| Key | Value | Example | Brief |
| --  | ---   | ---     | ---   |
| product | string | "iQ3" | iQ3:Garage door opener device <br>Light: Light Controller device <br>|
| version | string | "0.1" | JSON protocol version number, 0.1 for current version, reserved for future usage |
| data | JSON object | | |
| type | string | "set" | get: read <br> set: write <br> |
| name | string | "light_op" | Garage door opener light operation |
| value | JSON object | | |
| cmd | string | "on" | "on": turn the light on<br>"off": turn the light off<br>"toggle": toggle the light<br>|

> Note: light_st in the response is the light state known by the device at the moment the command is received (1: on, 0: off, -1: unknown), not the state after the command. When the garage door opener confirms the new state, the device sends a 'light_on' or 'light_off' notification (see 3.2), and the new state can also be read from light_st in the device status (see 3.1).

Error responses of this command:

| Response | Reason |
|-------|:---|
| {"result": "Fail", "info": "light_op: door protocol has no GDO light control (SecPlus 1.0/2.0 only)"} | The door protocol in use is not Security+ 1.0 / 2.0 |
| {"result": "Fail", "info": "light_op: cmd must be 'on', 'off', or 'toggle'"} | cmd is missing or not supported |
