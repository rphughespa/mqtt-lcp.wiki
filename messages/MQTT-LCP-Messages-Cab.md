# MQTT-LCP Cab Messages
## Cab Messages

CAB messages are used by throttles to pass requests to the command center.  It is assumed the actual physical command center is attached to a node application that is part of the MQTT-LCP network.

The throttles themselves could be native MQTT-LCP application nodes or they could be physical devices attached to other bus technologies. In the case of the latter, the other bus must be connected to the MQTT-LCP network via a bridge node application: WiThrottle server etc. The discussion of the conversion of WiThrottle commands to/from MQTT-LCP can be found on the pages for those applications. 

Since we have processing happening at both the throttle end and at the command center end, the CAB message flows are rather simple.  Basically, a throttle first connects to the command station.  Then the throttle establishes a "CAB" when it "acquires" one or more locos for that "CAB". A "CAB" represents a single loco or a consist of locos that are moved in unison.  A throttle may have many active cabs. A "CAB" may have many locos.

Once the locos have been acquired, they can be manipulated.  The throttle sends commands to move the loco(s) forward or backwards at a certain speed step.  Optionally, the loco(s) can be commanded to execute one or more of its build-in functions.

> The "speed" requested by the throttle is always a value between 0 and 100 percent, not speed steps.  The translation between speed percent and the actual loco speed step is handled in the command station application.  If the roster entry for a given loco has a "max speedstep" defined, that value is use as 100%.  If none is defined, 128 is used as the default.
  
> Please note the CAB commands do not contain any functionality to activate dcc stationary decoders to throw/close turnouts.  If a command station is to control stationary decoders the command station would subscribe to "SWITCH" type messages.  That way all switches, whether stationary decoder connected or connected directly to a node, would be controlled by the same type of messaging.  

> Track power is also controlled by switch messages. the "port-id" is "power", the desired is "on", "off", or "report"   

## Connect throttle to command station

Connect throttle "desktop-throttle" to command station "mqtt-dcc-command"

Request:<br />
Topic: `cmd/mqtt-lcp/cab/mqtt-dcc-command/desktop-throttle/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/mqtt-lcp/node/desktop-throttle/res",`<br />
`"node-id": "mqtt-dcc-command", "port-id":"desktop-throttle",`<br />
`"state": {"desired": "connect"}}}`<br />

Response:<br />
Topic: `cmd/mqtt-lcp/node/desktop-throttle/res`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804140, "session-id": "req:1577804139",`<br />
`"node-id": "mqtt-dcc-command", "port-id":"desktop-throttle",`<br />
`"state": {"desired": "connect", "reported": "connected"}}}`<br />

> Publishing a message with the state desired of "disconnect" will disconnect the throttle from the command station. Disconnection first stops all active locos and then releases all active cabs/locos in use by the throttle

Request:<br />
Topic: `cmd/mqtt-lcp/cab/mqtt-dcc-command/desktop-throttle/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/mqtt-lcp/node/desktop-throttle/res",`<br />
`"node-id": "mqtt-dcc-command", "port-id":"desktop-throttle",`<br />
`"state": {"desired": "disconnect"}}}`<br />

Response:<br />
Topic: `cmd/mqtt-lcp/node/desktop-throttle/res`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804140, "session-id": "req:1577804139",`<br />
`"node-id": "mqtt-dcc-command", "port-id":"desktop-throttle",`<br />
`"state": {"desired": "disconnect", "reported": "disconnected"}}}`<br />

## Acquire Locos: 

Acquire loco "1234" from command station "mqtt-dcc-command" for cab "cab-a" on throttle "desktop-throttle"

Request:<br />
Topic: `cmd/mqtt-lcp/cab/mqtt-dcc-command/desktop-throttle/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/mqtt-lcp/node/desktop-throttle/res",`<br />
`"node-id": "mqtt-dcc-command",  "port-id": "desktop-throttle", "cab-id":"cab-a", "loco-id": "1234",`<br />
`"state": {"desired": "acquire"}}}`<br />

Response:<br />
Topic: `cmd/mqtt-lcp/node/desktop-throttle/res`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139",`<br />
`"node-id": "mqtt-dcc-command",  "port-id": "desktop-throttle", "cab-id":"cab-a", "loco-id": "1234",`<br />
`"state": {"desired": "acquire", "reported": "acquired"}}}`<br />


> The "loco-id" used for a loco is the loco's numeric dcc address. There is not designation of long/short.  Addresses 127 or less are presumed "short", 128 and greater are presumed "long" 

> In some situations the reported state might be "steal-needed".  This indicates the loco is already is use by another throttle.  When a throttle receives a "steal-needed" it can request that the loco be "stolen" from it current throttle.  This is done by publishing another acquire request but using "steal" as the desired state. If the steal is successful, the reported state will be "stolen".  If the steal cannot be processed, the reported state will be "error"

## Release Locos: 

Release loco "1234" from command station "mqtt-dcc-command" for cab "cab-a" on throttle "desktop-throttle"

Request:<br />
Topic: `cmd/mqtt-lcp/cab/mqtt-dcc-command/desktop-throttle/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/mqtt-lcp/node/desktop-throttle/res",`<br />
`"node-id": "mqtt-dcc-command",  "port-id": "desktop-throttle", "cab-id":"cab-a", "loco-id": "1234",`<br />
`"state": {"desired": "release"}}}`<br />

Response:<br />
Topic: `cmd/mqtt-lcp/node/desktop-throttle/res`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139",`<br />
`"node-id": "mqtt-dcc-command",  "port-id": "desktop-throttle", "cab-id":"cab-a", "loco-id": "1234",`<br />
`"state": {"desired": "release", "reported": "released"}}}`<br />

> Publishing a message with the state desired of "release" will release either a single loco ("loco-id" specified) or all locos in a cab (no "loco-id" specified).  Before the locos are released they are first stopped.

## Move a Loco

When a loco is acquired it assumed:

* Direction: Forward
* Speed Step: 0

To set loco direction forward with speed 10, the throttle sends:

Request:<br />
Topic: `cmd/mqtt-lcp/cab/mqtt-dcc-command/desktop-throttle`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139", `<br />
`"respond-to": "cmd/mqtt-lcp/node/desktop-throttle/res",`<br />
`"node-id": "mqtt-dcc-command", "port-id": "desktop-throttle","cab-id":"cab-a", `<br />
`"state": {"desired": {"direction":"forward", "speed": 10}}}}`<br />

Response:<br />
Topic: `cmd/mqtt-lcp/node/desktop-throttle/res`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139", `<br />
`"node-id": "mqtt-dcc-command", "port-id": "desktop-throttle","cab-id":"cab-a", `<br />
`"state": {"desired": {"direction":"forward", :speed":10}, "reported": {"direction":"forward", "speed":10}}}}`<br />

> Note: If no "loco-id" is specified, all locos acquired by the CAB (a consist) are changed.  If only one loco in a consist is to be changed, specify a "loco-id" property.

> Note: a speed of -1 is a request for an emergency stop.

> Note:  The speed and direction can both be set at the same time or individually.  For example, to change only the speed send "state": {"desired": {"speed": 10}}.


## Loco Functions

Loco function can be activated by the throttle sending:

Request:<br />
Topic: `cmd/mqtt-lcp/cab/mqtt-dcc-command/desktop-throttle`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139", `<br />
`"respond-to": "cmd/mqtt-lcp/node/desktop-throttle/res",`<br />
`"node-id": "mqtt-dcc-command", "port-id": "desktop-throttle","cab-id":"cab-a", `<br />
`"state": {"desired": {"function":5, "state":"on}}}}`<br />

Response:<br />
Topic: `cmd/mqtt-lcp/node/desktop-throttle/res`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139", `<br />
`"node-id": "mqtt-dcc-command", "port-id": "desktop-throttle","cab-id":"cab-a", `<br />
`"state": {"desired": {"function":5, "state":"on}, "reported": {"desired": {"function":5, "state":"on}}}}`<br />

## Consists

Consists are created by a simple extension of the single loco acquire.  Just publish an acquire for each loco to be included in the consists.  All locos acquired by a CAB can be moved as a group.

In cases where the loco being added to a consist is not facing in the same direction as the others, add a "direction" property to the acquire request:

Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/mqtt-lcp/node/desktop-throttle/res",`<br />
`"node-id": "mqtt-dcc-command",  "port-id": "desktop-throttle", "cab-id":"cab-a", "loco-id": "1234",`<br />
`"state": {"desired": "acquire"}, "metadata":{"direction": "reverse"}}}`<br />

By default, function commands, except lights(F0), are send to all locos in a consist.  If this is not what is desired, disable this action on a loco by loco basis by adding a "functions" property to the acquire request:

Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/mqtt-lcp/node/desktop-throttle/res",`<br />
`"node-id": "mqtt-dcc-command",  "port-id": "desktop-throttle", "cab-id":"cab-a", "loco-id": "1234",`<br />
`"state": {"desired": "acquire"}, "metadata":{"functions": "disabled"}}}`<br />

> The default action occurs when no "loco-id" is specified.  If a "loco-id" is specified the function command involved is only sent to that single loco.

The light function, F0, is only sent to the "lead" loco.  When the direction is "forward", the default "lead" loco is the first loco acquired by the CAB.  When the direction is "reverse", the last loco acquired by the CAB is the default "lead".  

The "lead" loco can be set explicitly by publishing a "set-lead" request:

Request:<br />
Topic: `cmd/mqtt-lcp/cab/mqtt-dcc-command/desktop-throttle/req`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/mqtt-lcp/node/desktop-throttle/res",`<br />
`"node-id": "mqtt-dcc-command",  "port-id": "desktop-throttle", "cab-id":"cab-a", "loco-id": "1234",`<br />
`"state": {"desired": "set-lead"}}}`<br />



Response:<br />
Topic: `cmd/mqtt-lcp/node/desktop-throttle/res`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139",`<br />
`"node-id": "mqtt-dcc-command",  "port-id": "desktop-throttle", "cab-id":"cab-a", "loco-id": "1234",`<br />
`"state": {"desired": "set-lead", "reported": "lead-set"}}}`<br />

