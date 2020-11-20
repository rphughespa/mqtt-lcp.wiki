# MQTT-LCP Cab Messages
## Cab Messages

CAB messages are used by throttles to pass requests to the command center.  It is assumed the actual physical command center is attached to a node application that is part of the MQTT-LCP network.

The throttles themselves could be a native MQTT-LCP nodes or they could be physical devices attached to other bus technologies. In the case of the latter, the other bus must be connected to the MQTT-LCP network via a bridge node application: WiThrottle bridge, Loconet bridge, etc. The discussion of the conversion of Loconet or WiThrottle commands to/from MQTT-LCP can be found on the pages for those bridge applications. 

Since we have processing happening at both the throttle end and at the command center end, the CAB messages are rather simple.  Basically, a throttle "acquires" one or more locos. Then the throttle sends command to move the loco(s) forward or backwards at a certain speed step.  Optionally, the loco(s) can be commanded to execute one or more of its build-in functions.

Older throttle devices only could control one train(consist) at a time.  However, newer throttle devices can control server sets of locos at the same time.  For the sake of sanity, lets separate the messaging for the throttle device from the messaging to control locos.

A physical throttle device will be identified via the "node-id" property in the messages it sends.  Each group of locos controlled as a single entity will be called a cab.

> Note: Loco dcc ids are handled in different ways in model railroad protocols. One protocol appends a "S" or "L" to the dcc id to explicitly designate the address as short of long.  Other protocols use an implicit methods.  Addresses less than 128 are short addresses.  128 and higher address are long addresses. MQTT-LCP take the latter, implicit approach.  

> In the MQTT-LCP JSON message payloads, dcc ids are coded as strings containing 1-4 integer digits (no leading zeros).<br />
* Examples:
* * "identity" : "345"
* * "identity" : "1234"
* not -
* * "identity" : 345  - not a string
* * "identity" : "0345"  - leading zero

Because the command station handle many different throttle at one time, wee need to make a sligh change to the message topics and bodies to accommodate throttles. The CAB messages use a slightly different topic structure that other messages.  Instead of  ".../node-id/port-id/..." type topics, CAB messages use ".../node-id/throttle-id/cab-id/..." structure.  In the message bodies, "node-id" is used for the "throttle-id" and "port-id" is used for the "cab-id". 
 
Each logicl cab can control a single physical loco or a consist of locos.  A single physical throttle device can have many cabs but each must have a unique "port-id".

> Please note the lack of CAB commands to activate dcc stationary decoders that throw/close turnouts.  If a command station controls stationary decoders the command station would subscribe to "SWITCH" type messages.  That way all switches, whether stationary decoder connected or connected directly to a node would be controlled by the same type of messaging.      

## Connect / Disconnect Throttle Device

Each physical throttle device must connect to the command station node.  Once connected they can acquire and manipulate locos:

Connect Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-command/desktop-throttle/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/res",`<br />
`"node-id": "desktop-throttle",`<br />
`"state": {"desired": "connect"}}`<br />

Response:<br />
Topic: `cmd/trains/node/desktop-throttle/res`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139",`<br />
`"node-id": "desktop-throttle", `<br />
`"state": {"desired": "connect", "reported": "connected"}}`<br />

Disconnect Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-command/desktop-throttle/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/res",`<br />
`"node-id": "desktop-throttle",`<br />
`"state": {"desired": "disconnect"}}`<br />

## Acquire / Release Locos

Once connected, a throttle may acquire (reserve), a loco for its use. Each "ACQUIRE" represents adding a loco to a "CAB". 

> Note: Cab names must be unique within any given throttle. To be compatible with withrottle devices, a single character is used to differentiate between the cab names.  BY convention the unique character used is the last character of the cab name. Use names like "cab-1", cab-a", etc. 

The throttle node will publish an acquire request to the command center application node:

Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-command/desktop-throttle/cab-1/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/cab-1/res",`<br />
`"node-id": "desktop-throttle", "port-id": "cab-1", "identity":"1234",`<br /> 
`"state": {"desired": "acquire"},`<br />
`"metadata":{"name":"prr-gg1-green-1234"}}}`<br />

Response:<br />
Topic: `cmd/trains/node/desktop-throttle/cab-1/res`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139",`<br />
`"node-id": "desktop-throttle", "port-id":"cab-1", "identity": "1234",`<br />
`"state": {"desired": "acquired", "reported": "acquired"}}}}`<br />

> The "identity" used for a loco should be its dcc address, "1234".  Unlike withrottle, both long and short ids are simple integers without the leading "L",or "S".  Any dcc id less that 127 is assumed to be a short address.

Sensor:<br />
Topic: `dt/trains/sensor/mqtt-dcc-command/desktop-throttle/cab-1`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590344126, "session-id": "dt:1590344155",`<br />
`"node-id": "desktop-throttle", "port-id": "cab-1", "identity":"1234",`<br />
`"state": {"reported": "acquired"}}}`<br />


What if the loco is already in use?

The command station will report a state of "steel-needed" if the loco (or any loco in a consist list) is currently is use by another throttle. At that point the requesting throttle has two options:

*  Accept that the loco is busy and choose another loco to control.
*  "STEAL" : Request that command station pass control of the loco from its exiting throttle to the requesting throttle. 

To steal a loco a throttle issues another acquire type request but uses "steal" as the desired state:

Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-command/throttle/cab-1/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/cab-1/res",`<br />
`"node-id": "desktop-throttle", "port-id": "cab-1","identity":"1234",`<br /> 
`"state": {"desired": "`**steal**`"}, `<br />`"metadata":{"name":"prr-gg1-green-1234"}}}`<br />

To release a loco, publish a release request:

Release a single loco Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-command/desktop-throttle/cab-1/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/cab-1/res",`<br />
`"node-id": "desktop-throttle", "port-id": "cab-1","identity":"1234",`<br /> 
`"state": {"desired": "release"}}}`<br />

Release a all locos acquired by a cab Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-command/desktop-throttle/cab-1/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/res",`<br />
`"node-id": "desktop-throttle", "port-id": "cab-1", "identity":"*all"`<br /> 
`"state": {"desired": "release"}}}`<br />

> Note: When a throttle disconnects, all loco acquired by its cabs will be released.

## Move a Loco

When a loco is acquired it assumed:

* Direction: Forward
* Speed Step: 0

To move an acquired loco, the throttle sends commands to set the direction or speed of the loco(s) in the cab:

Direction Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-command/desktop-throttle/cab-1/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/cab-1/res",`<br />
`"node-id": "desktop-throttle", "port-id": "cab-1",`<br />
`"state": {"desired": {"direction":"forward"}}}`<br />

Speed Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-command/desktop-throttle/cab-1/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/cab-1/res",`<br />
`"node-id": "desktop-throttle", "port-id": "cab-1",`<br />
`"state": {"desired": {"speed":12}}}`<br />

* stop: speed = 0
* emergency stop: speed = -1

Speed Response:<br />
Topic: `cmd/trains/node/desktop-throttle/cab-1/res`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139",`<br />
`"node-id": "mqtt-dcc-command", "port-id": "cab-1",`<br />
`"state": {"desired": {"speed":12}, "reported": {"speed":12}}}`<br />



## Loco Functions

Loco function can be activated by the throttle sending:

Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-bridge/desktop-throttle/cab-1/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/cab-1/res",`<br />
`"node-id": "desktop-throttle", "port-id": "cab-1",`<br />
`"state": {"desired": {"function":5, "action":"on"}}}`<br />

Response:<br />
Topic: `cmd/trains/node/desktop-throttle/cab-1/res`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139",`<br />
`"node-id": "desktop-throttle", "port-id": "cab-1",`<br />
`"state": {"desired": {"function":5, "action":"on"}, "reported": {"function":5, "action":"on"}}}`<br />

## Consists

Consists are acquired by a simple extension of the single loco acquire. Just send multiple acquire commands for a single cab id.  The first loco acquired for the cab is assumed to be the lead loco.  If you need to designate another loco as the lead, send a "set lead" request.
The "light" function function 0, is only sent to the lead loco if one is designated.  If a lead loco has not been assigned, the light function is sent to the first loco acquired for the cab when in normal direction or the last loco in the cab if in reverse direction.

All other function are sent to all locos unless they were acquired with the metadata tag: "functions":"no".

If you only want to send a specific loco a function request just include the "identity" in the function request command.

Loco can also be acquired with the metadata tag: "direction":"reverse" indicating it is facing an opposite direction to the rest of the consist.  Direction requests sent to these locos will be reversed from the direction command sent to the other members of the consist.
  
  
Acquire First Loco Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-bridge/desktop-throttle/cab-1/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/cab-1/res",`<br />
`"node-id": "desktop-throttle", "port-id": "cab-1", "identity":"1111"`<br />
`"state": {"desired": "acquire"}}}`<br />

Acquire Second Loco Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-bridge/desktop-throttle/cab-1/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/cab-1/res",`<br />
`"node-id": "desktop-throttle", "port-id": "cab-1", "identity":"2222"`<br />
`"state": {"desired": "acquire"}}}`<br />

Acquire Third Loco Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-bridge/desktop-throttle/cab-1/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/cab-1/res",`<br />
`"node-id": "desktop-throttle", "port-id": "cab-1", "identity":"3333"`<br />
`"state": {"desired": "acquire"}, "metadata":{"functions":"no"}}}`<br />

Acquire Fourth loco Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-bridge/desktop-throttle/cab-1/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/cab-1/res",`<br />
`"node-id": "desktop-throttle", "port-id": "cab-1", "identity":"4444"`<br />
`"state": {"desired": "acquire"}, "metadata":{"direction":"reversed"}}}`<br />

Set Third Loco as Lead Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-bridge/desktop-throttle/cab-1/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/cab-1/res",`<br />
`"node-id": "desktop-throttle", "port-id": "cab-1", "identity":"3333"`<br />
`"state": {"desired": "set-lead"}}}`<br />

Set Function 5 Request:

> Only sent to locos 1111, 2222, and 4444. Loco 3333 has functions disabled

Topic: `cmd/trains/cab/mqtt-dcc-bridge/desktop-throttle/cab-1/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/cab-1/res",`<br />
`"node-id": "desktop-throttle", "port-id": "cab-1"`<br />
`"state": {"desired": {"function":5, "action":"on"}}}`<br />

Set Function 8 Request:

> Only sent to locos 2222 because "identity" is specified in request.

Topic: `cmd/trains/cab/mqtt-dcc-bridge/desktop-throttle/cab-1/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/cab-1//res",`<br />
`"node-id": "desktop-throttle", "port-id": "cab-1", "identity":"2222"`<br />
`"state": {"desired": {"function":8, "action":"on"}}}`<br />





