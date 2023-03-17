# MQTT-LCP Tower Messages
## Tower Messages

### Tower Messages
The "TOWER" messages are intended to supply individual nodes with information they may need about the trackside devices on the layout.  It is the non-loco side of the layout.  Think of the TOWER messages as an MQTT message equivalent to a REST interface on a web site.  Nodes will ask the registry node for information in a MQTT command request message and the the registry will respond with the information in a command response message.

## Inventory Messages
The most important part of the tower activity revolves around maintaining an inventory of trade side devices.  Each individual node that controls trackside devices has a configuration of its devices. For example, node "switching yard" may have three turnout switch motors defined as pins on a server controller.  For other application to use these devices the information about the switch motors must be shared.  It is the responsibility of the tower to handle the distribution of this information.

### Collecting Inventory from Nodes
The tower subscribes to "PING" message from all nodes on the layout.  When a PING is detected from a new node or a node that has been offline for a while, the tower publishes a request to the node to report its inventory of the ports it supports:

Request:
Topic: cmd/mqtt-lcp/tower/mqtt-switch-yard/inventory/req
Body: {"tower": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",
"respond-to": "cmd/mqtt-lcp/node/mqtt-tower/inventory/res",
"node-id": "mqtt-switch-yard", "port-id":"inventory",
"state": {"desired": "report"}}}

Response:
Topic: cmd/mqtt-lcp/node/mqtt-tower/inventory/res
Body: {"cab": {"version": "1.0", "timestamp": 1577804140, "session-id": "req:1577804139",
"node-id": mqtt-switch-yard", "port-id":"inventory",
"state": {"desired": "report", "reported": "report"}, "metadata":
{"inventory":{"switches":[{"node-id":"mqtt-switch-yard", "port-id":"track-1", "state":"closed"},
{"node-id": "mqtt-switch-yard","port-id":"track-2", "state":"thrown"},
{"node-id": "mqtt-switch-yard","port-id":"track-3", "state":"closed"}]}}}}

### Reporting Inventory
When a throttle node (or other interested nodes) connect to the network, they may need to get a current list 
of the devices attached to the layout. To obtain this information, the node makes a request 
to the tower to ask it to report its inventory of switches, signals and other devices

Request:
Topic: cmd/mqtt-lcp/tower/mqtt-tower/inventory/req
Body: {"tower": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",
"respond-to": "cmd/mqtt-lcp/node/mqtt-throttle-1/inventory/res",
"node-id": "mqtt-tower", "port-id":"inventory",
"state": {"desired": "report"}}}

Response:
Topic: cmd/mqtt-lcp/node/mqtt-throttle-1/inventory/res
Body: {"cab": {"version": "1.0", "timestamp": 1577804140, "session-id": "req:1577804139",
"node-id": "mqtt-tower", "port-id":"inventory",
"state": {"desired": "report", "reported": "report"}, "metadata":
{"inventory":{"switches":[{"node-id":"mqtt-switch-yard", "port-id":"track-1", "state":"closed"},
{"node-id": "mqtt-switch-yard","port-id":"track-2", "state":"thrown"},
{"node-id": "mqtt-switch-yard","port-id":"track-3", "state":"closed"}]},
{"signals":[{"node-id":"mqtt-main-line","port-id":"1234","state":"approach"}}}

When the inventory is requested the tower will report the current state of the devices.  To keep current with
state changes the requesting node will also need to subscribe to changes reported as data messages.

Data:
Topic: dt/mqtt-lcp/switch/#
Body: {"switch": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",
"node-id": "mqtt-switch-yard", "port-id":"track-3",
"state": {"reported":"thrown"}}}

Since the inventory can change over time, the tower should publish a data message to notify
interested nodes that the inventory has changed.  This will allow those nodes too request a fresh copy
of the inventory.

Data:
Topic: dt/mqtt-lcp/tower/+/inventory
Body: {"tower": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",
"node-id": "mqtt-tower", "port-id":"inventory",
"state": {"reported":"changed"}}}

In addition to inventory information, the tower node should report many different types of information:

* fastclock : the fast clock for the layout
* dashboard : collection of last ping times from nodes: which node is up and running and which are not

# MQTT-LCP Fastclock Messages

### Fastclock Messages

The "FASTCLOCK" messages are published to allow nodes to synchronize their clocks, both realtime and fast time. The time data is contained within the metadata tag. There is a "current" (real) time data area and a "fastclock" data area for the fast time. Additionally, the fast to real time data update ratio is published.

Since the fastclock can be paused, the "state" tag reports whether the fast clock is running, "run", or stopped, "paused".

Example:

Topic: `dt/mqtt-lcp/tower/mqtt-tower/fastclock/req`<br />
Body: `{"fastclock": {"version": "1.0", "timestamp": 1590338228, "session-id": "dt1590338228",`<br />
`"node-id:": "mqtt-registry","port-id":"fastclock",`<br />
`"state": {"reported": "run"},`<br />
`"metadata": {"fastclock": {`<br />
`"current": {"epoch": 1605207418, "datetime": "2020-11-12T13:56:58"},`<br />
`"fastclock":{"epoch": 1605213628, "datetime": "2020-11-12T15:40:28"},`<br />
`"ratio": 4}}}}`<br />

The fastclock can be stopped and reset (set to current time) via command request sent to the publishing node, usually a node like the registry:

Stop the Fastclock:

Topic: `cmd/mqtt-lcp/tower/mqtt-tower/fastclock/req`<br />
Body: `{"fastclock": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/mqtt-lcp/node/desktop-throttle/res",`<br />
`"node-id": "mqtt-registry", "port-id": "fastclock",`<br />
`"state": {"desired": "pause"}}}`<br />

Restart the Fastclock:

Topic : `cmd/mqtt-lcp/tower/mqtt-registry/fastclock/req`<br />
Body: `{"fastclock": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/mqtt-lcp/node/desktop-throttle/res",`<br />
`"node-id": "mqtt-registry", "port-id": "fastclock",`<br />
`"state": {"desired": "run"}}}`<br />

Reset the Fastclock:

Topic : `cmd/mqtt-lcp/tower/mqtt-registry/fastclock/req`<br />
Body: `{"fastclock": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/mqtt-lcp/node/desktop-throttle/res",`<br />
`"node-id": "mqtt-registry", "port-id": "fastclock",`<br />
`"state": {"desired": "reset"}}}`<br />

### Dashboard Message

The registry subscribes to all PING messages published by the node applications.  A table is built internally keeping track of the last time an application node "pinged".  If no ping has been received within a configurable time frame, the node is marked as in "error".  This information is a available view via report request. It is periodically published as a dta type message.

Topic: `dt/mqtt-lcp/tower/mqtt-tower/dashboard`<br />
Body: `{"tower": {"version": "1.0", "timestamp": 1590446006, "session-id": "dt1590446006",`<br />
`"node-id": "mqtt-tower","port-id":"dashboard",`<br />
`"state":{"desired":"report"},`<br />
`"metadata": {"name": "dashboard", "description": "dashboard of running applications",`<br />
`"nodes": {`<br />
`"mqtt-broker-supervisor":{"node-id": "mqtt-broker-supervisor", "timestamp": 1590445994, "status": "run"},`<br />
`"mqtt-registry":{"node-id": "mqtt-registry", "timestamp": 1590445994, "status": "run"},`<br />
`"mqtt-bayside-tower-supervisor":{"node-id": "mqtt-zero1-supervisor", "timestamp": 0, "status": "error"},`<br />
`"mqtt-city-tower-supervisor":{"node-id": "mqtt-zero2-supervisor", "timestamp": 1590445997, "status": "run"},`<br />
`"mqtt-rural-tower-supervisor": {"node-id": "mqtt-zero3-supervisor", "timestamp": 1590445993, "status": "run"}}}}`<br />

