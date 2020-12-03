# MQTT-LCP Cab Messages
## Cab Messages

CAB messages are used by throttles to pass requests to the command center.  It is assumed the actual physical command center is attached to a node application, a dcc-bridge, that is part of the MQTT-LCP network.

The throttles themself could be a native MQTT-LCP nodes or they could be physical devices attached to other bus technologies. In the case of the latter, the other bus must be connected to the MQTT-LCP network via a bridge node application: WiThrottle bridge, Loconet bridge, etc. The discussion of the conversion of Loconet or WiThrottle commands to/from MQTT-LCP can be found on the pages for those bridge applications. 

Since we have processing happening at both the throttle end and at the command center end, the CAB messages are rather simple.  Basically, a throttle first establishes a "CAB" then it "acquires" one or more locos for that "CAB". A "CAB" represents a single loco or a consist os locos that are moved in unison.

Once the locos have been acquired, thet can be moved.  Then the throttle sends command to move the loco(s) forward or backwards at a certain speed step.  Optionally, the loco(s) can be commanded to execute one or more of its build-in functions.

> Please note the lack of commands to activate dcc stationary decoders to throw/close turnouts.  If a command station is to control stationary decoders the dcc bridge node connected to the command station would subscribe to "SWITCH" type messages.  That way all switches, whether stationary decoder connected or connected directly to a node would be controlled by the same type of messaging.      

## Establish and connect to a CAB

Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-command/desktop-throttle-a/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/res",`<br />
`"node-id": "mqtt-dcc-command", "port-id":"desktop-throttle-a",`<br />
`"state": {"desired": "connect"}}}`<br />

Response:<br />
Topic: `cmd/trains/node/desktop-throttle/res`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804140, "session-id": "req:1577804139",`<br />
`"node-id": "desktop-throttle", `<br />
`"state": {"desired": "connect", "reported": "connected"}}}`<br />


## Acquire / Release Locos

To acquire, reserve, a loco for its use, the throttle node will send a request to the command center node:

Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-command/desktop-throttle-a/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"res-topic": "cmd/trains/node/desktop-throttle/res",`<br />
`"node-id": "mqtt-dcc-command",  "port-id": "desktop-throttle-a", "loco-id": "1234",`<br />
`"state": {"desired": "acquire"}}}`<br />

Response:<br />
Topic: `cmd/trains/node/desktop-throttle/res`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139",`<br />
`"node-id": "mqtt-dcc-bridge", "port-id": "desktop-throttle-a", "loco-id": "1234",`<br />
`"state": {"desired": "acquire", "reported": "acquired"}}}`<br />


> The "loco-id" used for a loco is assumed to be the loco's numeric dcc address.

> In some situations the reported state might be "steal-needed".  This indicates the loco is already is use by another throttle.  When a throttle recieves a "steal-needed" it can request that the loco be "stolen" from it current throttle by publishing another acquire request but using "steal" as the desired state. If the steal is successful, the reported state will be "stolen".  If the steal cannot be processed, the reported state will be "error"
  
## Move a Loco

When a loco is acquired it assumed:

* Direction: Forward
* Speed Step: 0

To set loco direction forward, the throttle sends:

Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-command/desktop-throttle-a`<br />
Body: '{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139", `
`"res-topic": "cmd/trains/node/desktop-throttle/desktop-throttle-a/res",'<br />
`"node-id": "mqtt-dcc-command", "port-id": "desktop-throttle-a",`<br />
`"res-topic": "cmd/trains/node/desktop-throttle/cab-a/res",'<br />
`"state": {"desired": {"direction":"forward"}}}}'

Response:<br />
Topic: `cmd/trains/node/desktop-throttle/desktop-throttle-a/res`<br />
Body: '{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139", `
`"node-id": "desktop-throttle", "port-id": "desktop-throttle-a",`<br />
`"res-topic": "cmd/trains/node/desktop-throttle/cab-a/res",'<br />
`"state": {"desired": {"direction":"forward"}, "reported": {"direction":"forward"}}}}'

> Note: If no "loco-id" is specified, all locos acquired by the CAB are set to forward.  If only one loco in the consist is to be address, add a "loco-id" property.


To set loco speed, the throttle sends:

Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-command/desktop-throttle-a`<br />
Body: '{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139", `
`"res-topic": "cmd/trains/node/desktop-throttle/desktop-throttle-a/res",'<br />
`"node-id": "mqtt-dcc-command", "port-id": "desktop-throttle-a",`<br />
`"res-topic": "cmd/trains/node/desktop-throttle/cab-a/res",'<br />
`"state": {"desired": {"speed":12}}}}'

Response:<br />
Topic: `cmd/trains/node/desktop-throttle/desktop-throttle-a/res`<br />
Body: '{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139", `
`"node-id": "desktop-throttle", "port-id": "desktop-throttle-a",`<br />
`"res-topic": "cmd/trains/node/desktop-throttle/cab-a/res",'<br />
`"state": {"desired": {"speed":12}, "reported": {"speed":12}}}}'

## Loco Functions

Loco function can be activated by the throttle sending:

Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-command/desktop-throttle-a`<br />
Body: '{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139", `
`"res-topic": "cmd/trains/node/desktop-throttle/desktop-throttle-a/res",'<br />
`"node-id": "mqtt-dcc-command", "port-id": "desktop-throttle-a",`<br />
`"res-topic": "cmd/trains/node/desktop-throttle/cab-a/res",'<br />
`"state": {"desired": {"function":5, "state":"on}}}}'

Response:<br />
Topic: `cmd/trains/node/desktop-throttle/desktop-throttle-a/res`<br />
Body: '{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139", `
`"node-id": "desktop-throttle", "port-id": "desktop-throttle-a",`<br />
`"res-topic": "cmd/trains/node/desktop-throttle/cab-a/res",`<br />
`"state": {"desired": {"function":5, "state":"on}, "reported": {"desired": {"function":5, "state":"on}}}}`<br />
## Consists

Consists are acquired by a simple extension of the single loco acquire.  Just include a consist list in the metadata section of the acquire request. Use the lead loco's id as the port.  Thereafter, any request using the lead loco id will be applied to all locos in the consists.

> Any loco not facing in the same direction as the lead loco should be marked as "reverse" in the consist list.
> Any loco that should not have functions applied to it should be marked as "no" in the function section of the consist list.

Request:<br />
Topic: `cmd/trains/cab/mqtt-dcc-bridge/1234`<br />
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

