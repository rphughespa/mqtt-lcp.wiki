# MQTT-LCP Messages Cab
## Cab Messages

CAB messages are used by throttles to pass requests to the command center.  It is assumed the actual physical command center is attached to a node application that is part of the MQTT-LCP network.

The throttles themselves could be a native MQTT-LCP nodes or they could be physical devices attached to other bus technologies. In the case of the latter, the other bus must be connected to the MQTT-LCP network via a bridge node application: WiThrottle bridge, Loconet bridge, etc. The discussion of the conversion of Loconet or WiThrottle commands to/from MQTT-LCP can be found on the pages for those bridge applications. 

Since we have processing happening at both the throttle end and at the command center end, the CAB messages are rather simple.  Basically, a throttle "acquires" one or more locos. Then the throttle sends command to move the loco(s) forward or backwards at a certain speed step.  Optionally, the loco(s) can be commanded to execute one or more of its build-in functions.

Older throttle devices only could control one train(consist) at a time.  However, newer throttle devices can control server sets of locos at the same time.  For the sake of sanity, lets separate the messaging for the throttle device from the messaging to control locos.

A physical throttle device will be identified via the "node-id" property in the messages it sends.  Each group of locos controlled as a single entity will be called a cab.

> Note: The Withrottle protocol uses the term "multi-throttle". 
 
Each cab will be identified in the messaging via the "port-id" property. Each cab can control a single loco or a consist of locos.  In the case of a consist, the "port-id" would be the id of the lead loco. A single physical throttle device can have many cabs but each must have a unique "port-id".

> Please note the lack of CAB commands to activate dcc stationary decoders that throw/close turnouts.  If a command station is to control stationary decoders the command station would subscribe to "SWITCH" type messages.  That way all switches, whether stationary decoder connected or connected directly to a node would be controlled by the same type of messaging.      

## Connect / Disconnect Throttle Device

Each physical throttle device must connect to the command station node.  Once connected they can acquire and manipulate locos:

Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-bridge/throttle/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"node-id": "desktop-throttle", "res-topic": "cmd/trains/node/desktop-throttle/res",`<br />
`"state": {"desired": "connect"}}`<br />

Response:<br />
Topic: `cmd/trains/node/throttle-1/res`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139",`<br />
`"node-id": "mqtt-dcc-bridge", `<br />
`"state": {"desired": "connect", "reported": "connected"}}`<br />

Sensor:<br />
Topic: `dt/trains/sensor/mqtt-dcc-bridge/throttle`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590344126, "session-id": "dt:1590344155",`<br />
`"node-id": "mqtt-dcc-bridge", "port-id": "throttle",`<br />
`"state": {"reported": "connected"}} `<br />


## Acquire / Release Locos

Once connected, a throttle may acquire (reserve), a loco for its use. Each "ACQUIRE" represents a new logical "CAB". The throttle node will send a request to the command center bridge app:

Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-bridge/1234/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139", "node-id": "throttle-1", "port-id": "1234", "res-topic": "cmd/trains/node/throttle-1/res", `<br />`"state": {"desired": "acquire"}, `<br />`"metadata":{"dcc-id":"1234", "name":"prr-gg1-green-1234"}}}`<br />

Response:<br />
Topic: `cmd/trains/node/throttle-1/res`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139", "node-id": "mqtt-dcc-bridge", "port-id": "1234", `<br />`"state": {"desired": "acquire", "reported": "acquired"},`<br />`"metadata":{"dcc-address":"1234", "name":"prr-gg1-green-1234"}}}`<br />

> The "port" used for a loco can be either its dcc address, "1234" or its name in the roster, "prr-gg1-green-1234".  Using loco names in MQTT topics mandates they conform to MQTT naming rules (lowercase a-z, 0-9, and hyphen). Both the dcc address and roster name should appear in the metadata

Sensor:<br />
Topic: `dt/trains/sensor/mqtt-dcc-bridge/1234`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590344126, "session-id": "dt:1590344155", "node-id": "mqtt-dcc-bridge", "port-id": "1234", `<br />`"state": {"reported": "acquired"}, `<br />`metadata:{"dcc-address":"1234, "name":"prr-gg1-green-1234", "throttle":"throttle-1"}}}`<br />

What if the loco is already in use?

The command stations will report a state of "busy" if the loco (or any loco in a consist list) is currently is use by another throttle. At that point the requesting throttle has three options
*  Accept that the loco is busy and choose another loco to control.
*  "STEAL" : Request that command station pass control of the loco from its exiting throttle to the requesting throttle. 
*  "SHARE" : Request the the command station allows both the existing throttle and the requesting throttle both control the loco at the same time. 

> "STEAL" and "SHARE"?<br /><br />It seems that different systems deal with "busy" locos in different ways. Some systems implement a "STEAL" operation that moves control of a busy loco from one throttle to a second throttle.  Other systems also do a "STEAL" operation that in practice is implemented as two throttles sharing access to the same loco.<br /><br />For MQTT-LCP messaging purposes, "STEAL" and "SHARE" are defined as separate operations.  It is up to the throttles and command stations to decide whether and how either or both "STEAL" / "SHARE" are implemented.

## Move a Loco

When a loco is acquired it assumed:

* Direction: Forward
* Speed Step: 0

To move an acquired loco, the throttle sends:

Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-bridge/1234/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139", "node-id": "throttle-1", "port-id": "1234", "res-topic": "cmd/trains/node/throttle-1/res", `<br />`"state": {"desired": {"speed":12, "direction":"forward"}}, `<br />`"metadata":{"dcc-id":"1234, "name":"prr-gg1-green-1234"}}}`<br />

Response:<br />
Topic: `cmd/trains/node/throttle-1/res`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139", "node-id": "mqtt-dcc-bridge", "port-id": "1234", `<br />`"state": {"desired": {"speed":12, "direction":"forward"}, "reported": {"speed":12, "direction":"forward"}},`<br />`"metadata":{"dcc-id":"1234", "name":"prr-gg1-green-1234"}}}`<br />

* stop: speed = 0
* emergency stop: speed = -1

## Loco Functions

Loco function can be activated by the throttle sending:

Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-bridge/1234/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139", "node-id": "throttle-1", "port-id": "1234", "res-topic": "cmd/trains/node/throttle-1/res", `<br />`"state": {"desired": {"function":5, "action":"on"}}, `<br />`metadata:{"dcc-id":"1234, "name":"prr-gg1-green-1234"}}}`<br />

Response:<br />
Topic: `cmd/trains/node/throttle-1/res`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139", "node-id": "mqtt-dcc-bridge", "port-id": "1234", `<br />`"state": {"desired": {"function":5, "action":"on"}, "reported": {"function":5, "action":"on"}},`<br />`metadata:{"dcc-id":"1234, "name":"prr-gg1-green-1234"}}}`<br />

## Consists

Consists are acquired by a simple extension of the single loco acquire.  Just include a consist list in the metadata section of the acquire request. Use the lead loco's id as the port.  Thereafter, any request using the lead loco id will be applied to all locos in the consists.

> Any loco not facing in the same direction as the lead loco should be marked as "reverse" in the consist list.
> Any loco that should not have functions applied to it should be marked as "no" in the function section of the consist list.

Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-bridge/1234/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139", "node-id": "throttle-1", "port-id": "1234", "res-topic": "cmd/trains/node/throttle-1/res", `<br />`"state": {"desired": "acquire"}, `<br />`"metadata":{"dcc-id":"1234", "name":"prr-gg1-green-1234", "consist":[`<br />`{"dcc-id":"1234", "name":"prr-gg1-green-1234", "direction":"forward", "functions":"yes"},`<br />`
{"dcc-id":"3467", "name":"prr-e8a-green-3467", "direction":"forward", "functions":"yes"},`<br />`
{"dcc-id":"3477", "name":"prr-e8b-green-3477", "direction":"reverse", "functions":"no"},`<br />`
{"dcc-id":"2865", "name":"prr-k4s-2865", "direction":"forward", "functions":"yes"}]}}}`<br />`

Response:<br />
Topic: `cmd/trains/node/throttle-1/res`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139", "node-id": "throttle-1", "port-id": "1234", "res-topic": "cmd/trains/node/throttle-1/res", `<br />`"state": {"desired": "acquire", "reported":"acquired"}, `<br />`"metadata":{"dcc-id":"1234", "name":"prr-gg1-green-1234", "consist":[`<br />`{"dcc-id":"1234", "name":"prr-gg1-green-1234", "direction":"forward", "functions":"yes"},`<br />`
{"dcc-id":"3467", "name":"prr-e8a-green-3467", "direction":"forward", "functions":"yes"},`<br />`
{"dcc-id":"3477", "name":"prr-e8b-green-3477", "direction":"reverse", "functions":"no"},`<br />`
{"dcc-id":"2865", "name":"prr-k4s-2865", "direction":"forward", "functions":"yes"}]}}}`<br />`

Sensor:<br />
Topic: `cmd/trains/sensor/mqtt-dcc-bridge/1234`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "dt:1577804155", "node-id": "mqtt-dcc-bridge", "port-id": "1234", `<br />`"state": {"reported":"acquired"}, `<br />`"metadata":{"dcc-id":"1234", "name":"prr-gg1-green-1234", "consist":[`<br />`{"dcc-id":"1234", "name":"prr-gg1-green-1234"},`<br />`
{"dcc-id":"3467", "name":"prr-e8a-green-3467"},`<br />`
{"dcc-id":"3477", "name":"prr-e8b-green-3477"},`<br />`
{"dcc-id":"2865", "name":"prr-k4s-2865"}]}}}`<br />`

