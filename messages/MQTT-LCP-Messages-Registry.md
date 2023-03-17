# MQTT-LCP Tower Messages
## Tower Messages

### Tower Messages
The "TOWER" messages are intended to supply individual nodes with information they may need about the trackside devices on the layout.  It is the non-loco side of the layout.  Think of the TOWER messages as an MQTT message equivalent to a REST interface on a web site.  Nodes will ask the registry node for information in a MQTT command request message and the the registry will respond with the information in a command response message.

## Inventory Messages
The most important part of the tower activity revolves around maintaining an inventory of trade side devices.  Each individual node that controls trackside devices has a configuration of its devices. For example, node "switching yard" may have three turnout switch motors defined as pins on a server controller.  For other application to use these devices the information about the switch motors must be shared.  It is the responsibility of the tower to handle the distribution of this information.

### Collecting Inventory from Nodes
The tower subscribes to "PING" message from all noes on the layout.  When a PING is detected fro a new node or a node that has been offline for a while, the tower publishes a request to the node to report its inventory of the port it supports:

Request:
Topic: cmd/mqtt-lcp/tower/mqtt-switch-yard/inventory/req
Body: {"tower": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",
"respond-to": "cmd/mqtt-lcp/node/mqtt-tower/inventory/res",
"node-id": "mqtt-switch-yard", "port-id":"inventory",
"state": {"desired": "report"}}}

Response:
Topic: cmd/mqtt-lcp/node/mqtt-tower/inventory/res
Body: {"cab": {"version": "1.0", "timestamp": 1577804140, "session-id": "req:1577804139",
"node-id": "Matt-switch-yard", "port-id":"inventory",
"state": {"desired": "report", "reported": "report"}, "metadata":
{"inventory":{"switches":[{"node-id":"mqtt-switch-yard", "port-id":"track-1", "state":"closed"},
{"node-id": "mqtt-switch-yard","port-id":"track-2", "state":"thrown"]}}

### Reporting Inventory
When a throttle node (or other interested nodes) connect to the network, they may need to get a current list 
of the devices attached to the layout. To obtain this information, the node makes a request 
to the tower to ask it to report its inventory of switches, signals and other devices

Request:
Topic: cmd/mqtt-lcp/tower/mqtt-tower/inventory/req
Body: {"tower": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",
"respond-to": "cmd/mqtt-lcp/node/mqtt-switch-yard/inventory/res",
"node-id": "mqtt-tower", "port-id":"inventory",
"state": {"desired": "report"}}}

Response:
Topic: cmd/mqtt-lcp/node/mqtt-switch-yard/inventory/res
Body: 

When the inventory is request the tower will report the current state of the devices.  To keep current with
state changes the node will also need to subscribe to changes report as data messages.

Data:
Topic: cmd/mqtt-lcp/tower/mqtt-switch-yard/inventory/req
Body: {"tower": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",
"respond-to": "cmd/mqtt-lcp/node/mqtt-tower/inventory/res",
"node-id": "mqtt-switch-yard", "port-id":"inventory",
"state": {"desired": "report"}}}
An example exchange might be to request a list of switches(turnouts) on the layout:

Report Switches:

Topic : `cmd/mqtt-lcp/switches/#/`<br />
Body: `{"switch": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"node-id": "mqtt-switch-yard","port-id":"track-1", `<br />
`"state": {"thrown"}}`<br />


The response from the registry node might be:

Topic: `cmd/trains/node/desktop-throttle/res`<br />
Body: `{"registry": {"version": "1.0", "timestamp": 1590444904, "session-id": "req:1577804139",`<br />
`"node-id": "mqtt-registry","port-id":"report", `<br />
`"state":{"desired":{"report":"switches"},"reported":{"report":"switches"}},`<br />
`"metadata": {"name": "switches", "description": "collection of switches",`<br />
`"items": [`<br />
`{"node-id": "bayside-switches", "port-id": "siding-north-east", "description": "Siding North East", "blocks": {"entry": "north-east", "through": "north", "diverge": "siding-north"}, "messages": {"command": "cmd/trains/switch/harris01/siding-north-east", "sensor": "dt/trains/sensor/harris01/siding-north-east"}},`<br /><br />
`{"node-id": "bayside-switches", "port-id": "siding-north-west", "description": "Siding North West", "blocks": {"entry": "north-west", "through": "north", "diverge": "north-siding"}, "messages": {"command": "cmd/trains/switch/harris01/siding-north-west", "sensor": "dt/trains/sensor/harris01/siding-north-west"}},`<br /><br />
`{"node-id": "bayside-switches", "port-id": "siding-south-east", "description": "Siding South East", "blocks": {"entry": "south-east", "through": "south", "diverge": "siding-south"}, "messages": {"command": "cmd/trains/switch/harris01/siding-south-east", "sensor": "dt/trains/sensor/harris01/siding-south-east"}},`<br /><br />
`{"node-id": "bayside-switches", "port-id": "siding-south-west", "description": "Siding South West", "blocks": {"entry": "south-west", "through": "south", "diverge": "siding-south"}, "messages": {"command": "cmd/trains/switch/harris01/siding-south-west", "sensor": "dt/trains/sensor/harris01/siding-south-west"}}]}}}`<br />

The response has information about four switches: Siding North East, Siding North West, Siding South East and Siding South West. For each switch the blocks attached to the entry, through and diverge aspect of the turnout are listed.  Also included is the topic to be used to send command to the switch and the topic to subscribe to to monitor the status of the switch.

In addition to switch information, the registry node should report many different types of information:

* roster - list of locos on the layout
* layout : definition of track segments used to build layout maps
* signals : definition of signals
* switches : definition of track turnouts and other switches
* warrants : definition of layout warrants used to automate how a loco can travel from point A to point B
* dashboard : collection of last ping times from nodes: who is up and running and who is not
* sensors : collection of sensor states

Of course, the metadata section of the report responses will vary by information type being reported.

Most of this information is fairly static and can be stored in a database or in a persistent JSON file.  

The dashboard and sensor state data are meant to be dynamic.  They are intended to be generated by the registry node by it listening for ping and sensor message published out on the network.  The purpose is to have a source of current status so that a throttle can receive current status information when it joins the network.

In addition to reporting data when requested, the registry also publishes out some information every few seconds:

### Fastclock Message

The "FASTCLOCK" message is published to allow other nodes to synchronize their clocks, both realtime and fast time. The time data is contained within the metadata tag.  There is a "current" (real) time data area and a "fastclock" data area for the fast time. Additionally, the fast to real time data update ratio is published.

Since the fastclock can be paused, the "state" tag reports whether the fast clock is running, "run", or stopped, "paused".

Example:

Body: `{"fastclock": {"version": "1.0", "timestamp": 1590338228, "session-id": "dt1590338228",`<br /> 
`"node-id:": "mqtt-registry",`<br />
`"state": {"reported": "run"},`<br /> 
`"metadata": {"fastclock": {`<br />
`"current": {"epoch": 1605207418, "datetime": "2020-11-12T13:56:58"},`<br /> 
`"fastclock":{"epoch": 1605213628, "datetime": "2020-11-12T15:40:28"},`<br />
`"ratio": 4}}}}`<br />

The fastclock can be stopped and reset (set to current time) via command request sent to the regsitry:

Stop the Fastclock"<br />
Topic : `cmd/trains/registry/mqtt-registry/fastclock/req`<br />
Body: `{"registry": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/res",`<br />
`"node-id": "mqtt-registry", "port-id": "fastclock",`<br />
`"state": {"desired": "pause"}}}`<br />

Restart the Fastclock"<br />
Topic : `cmd/trains/registry/mqtt-registry/fastclock/req`<br />
Body: `{"registry": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/res",`<br />
`"node-id": "mqtt-registry", "port-id": "fastclock",`<br />
`"state": {"desired": "run"}}}`<br />

Reset the Fastclock"<br />
Topic : `cmd/trains/registry/mqtt-registry/fastclock/req`<br />
Body: `{"registry": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/res",`<br />
`"node-id": "mqtt-registry", "port-id": "fastclock",`<br />
`"state": {"desired": "reset"}}}`<br />

### Dashboard Message

The registry subscribes to all PING messages published by the node applications.  A table is built internally keeping track of the last time an application node "pinged".  If no ping has been received within a configurable time frame, the node is marked as in "error".  This information is a available view via report request. It is periodically published as a dta type message.

Topic: `dt/trains/registry/mqtt-registry/dashboard`<br />
Body: `{"registry": {"version": "1.0", "timestamp": 1590446006, "session-id": "dt1590446006",`<br />
`"node-id": "mqtt-registry","port-id":"dashboard",`<br />
`"state":{"reported":{"report":"dashboard"}},`<br />
`"metadata": {"name": "dashboard", "description": "dashboard of running applications",`<br />
`"nodes": {`<br />
`"mqtt-broker-supervisor":{"node-id": "mqtt-broker-supervisor", "timestamp": 1590445994, "status": "run"},`<br />
`"mqtt-registry":{"node-id": "mqtt-registry", "timestamp": 1590445994, "status": "run"},`<br />
`"mqtt-bayside-tower-supervisor":{"node-id": "mqtt-zero1-supervisor", "timestamp": 0, "status": "error"},`<br />
`"mqtt-city-tower-supervisor":{"node-id": "mqtt-zero2-supervisor", "timestamp": 1590445997, "status": "run"},`<br />
`"mqtt-rural-tower-supervisor": {"node-id": "mqtt-zero3-supervisor", "timestamp": 1590445993, "status": "run"}}}}`<br />


### Discovery

The information about signals, switches, and sensor definition data is fairly static.  It does not really change during the operation of the layout.  It can be stored in a persistent store, file system or database.  However, on startup of the layout the registry can collect this information dynamically from the nodes connected to the layout.  

If configured to do so, the registry can send a node a request for an "inventory" of what devices the node supports.  The request is sent just after the registry detects the first "ping" from a node after startup.  The "inventory" transaction follows the standard command request / response procedures.

Report Inventory:
cmd/trains/node/harris01/
Topic : `cmd/trains/node/bayside-sensors/inventory/req`<br />
Body: `{"registry": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"node-id": "bayside-sensors", "port":"inventory",<br />
`res-topic": "cmd/trains/node/mqtt-registry/inventory/res",'<br />
`"state": {"desired": "inventory"}}}`<br />

The response from the node might be:

Topic: `cmd/trains/node/mqtt-registry/inventory/res`<br />
Body: `{"registry": {"version": "1.0", "timestamp": 1590444904, "session-id": "req:1577804139",`<br />
`"node-id": "bayside-sensors", "port":"inventory"`<br />
`"state": {"desired": {"report":"inventory"}, "reported": {"report":"inventory"}},`<br />
`"metadata": {"inventory": {"sensors": [`<br />
`{"node-id": "bayside-sensors", "port-id": "siding-north-east", "description": "Siding North East",`<br />
`"reported":"clear","timestamp":1590444815,"sensor-topic":"dt/trains/sensor/bayside-sensors/siding-north-east"},`<br />
`{"node-id": "bayside-sensors", "port-id": "siding-north-west", "description": "Siding North West"},`<br />
`"reported":"occupied","timestamp":1590444805,"sensor-topic":"dt/trains/sensor/bayside-sensors/siding-north-west"}]}}`<br />



  