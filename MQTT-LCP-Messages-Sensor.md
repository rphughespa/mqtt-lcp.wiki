# MQTT-LCP Messages Sensor

## Sensor Message

One of the most important aspects of using computers to control a model railroad is to be able to "read" the layout.  Is the steel mill turnout thrown or closed?  Is the signal at the entry of block 5 clear or approach? Is a block 5 clear or occupied? What is the id of the loco that just entered block 5?

To answer these question many devices have been build that create electrical signals that represent the state of a part of the layout.  The MQTT-LCP sensor message is designed so we can translate these electrical signals into data that can be shared with nodes on the layout.

## Publish Sensor State Changes

The basic sensor message is very simple. It is a "data" message that reports it data in the "state" tag of the body. The identity of the item being reported is encoded in the "node" and "port" tags. It should always be published whenever some state has changed.

Examples:

Switch:<br />
Topic: `dt/trains/sensor/bayside-sensors/steel-mill-siding`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121",`<br />
`"node-id": "bayside-sensors", "port-id": "steel-mill-siding",`<br />
`"state": {"reported": "thrown"}}}`<br />

Simple Block Detector:<br />
Topic: `dt/trains/sensor/bayside-sensors/block-5-main`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339122, "session-id": "dt:1590339121",`<br />
`"node-id": "bayside-sensors", "port-id": "block-5-main",`<br />
`"state": {"reported": "occupied"}}}
`<br />

Railcom Block Detector:<br />
Topic: `dt/trains/sensor/bayside-sensors/block-6-main`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339123, "session-id": "dt:1590339121",`<br />
`"node-id": "bayside-sensord", "port-id": "block-6-main", identity":"1234",`<br />
`"state": {"reported": "entered"},`<br /> 
`"metadata":{"type":"railcom"}}}

Transponding Block Detector:<br />
Topic: `dt/trains/sensor/bayside-sensors/block-7-main`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339124, "session-id": "dt:1590339121",`<br />
`"node-id": "bayside-sensord", "port-id": "block-7-main", identity":"4321",`<br />
`"state": {"reported": "exited"},`<br /> 
`"metadata":{"type":"transponding"}}}`<br />

Block Detector, Clear:<br />
Topic: `dt/trains/sensor/bayside-sensors/block-8-main`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339125, "session-id": "dt:1590339121",`<br />
`"node-id": "bayside-sensors", "port-id": "block-8-main",`<br />
`"state": {"reported": "clear"}}}`<br />

RFID Detector: <br />
Topic: `dt/trains/sensor/bayside-sensors/block-9-entry`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339126, "session-id": "dt:1590339121",`<br />
`"node-id": "bayside-sensors", "port-id": "block-9-entry", "identity":"0078592d5c50"`<br />
`"state": {"reported": "detected"}, "metadata": {"type": "rfid"}}}
`<br /> 

Spot Detector IR, reed switch:<br />
Topic: `dt/trains/sensor/bayside-sensors/block-10-entry`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339127, "session-id": "dt:1590339121",`<br />
`"node-id": "bayside-sensors", "port-id": "block-10-entry", '<br />
`"state": {"reported": "detected"}}}`<br /> 

Signal:<br />
Topic: `dt/trains/sensor/bayside-signals/block-10-entry`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339127, "session-id": "dt:1590339121",`<br />
`"node-id": "bayside-signals", "port-id": "block-10-entry", '<br />
`"state": {"reported": "approach"}}}`<br /> 


Command station track power:<br />
Topic: `dt/trains/sensor/mqtt-dcc-command/power`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339128, "session-id": "dt:1590339121",`<br />
`"node-id": "mqtt-dcc-command", "port-id": "power", `<br />
`"state": {"reported": "on"}`<br /> 

## Sensor Report

The registry subscribes to all sensor messages and maintains an up to date list of the current sensor statuses.  This list can be obtained by making a request for the sensor report from the registry.
  
Request for a sensor report:<br />


Report Sensors:

Topic : `cmd/trains/registry/mqtt-registry/report/req`<br />
Body: `{"registry": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/res",`<br /> 
`"node-id": "mqtt-registry", "port-id":"report"`<br />
`"state": {"desired": {"report":"sensors"}}}`<br />

The response from the registry node might be:

Topic: `cmd/trains/node/desktop-throttle/res`<br />
Body: `{"registry": {"version": "1.0", "timestamp": 1590444904, "session-id": "req:1577804139",`<br />
` "node-id": "desktop-throttle",`<br />
` "state": {"desired": {"report":"sensors}, "reported": {"report":"sensors}},`<br />
`"metadata": {`<br />
`"inventory": {`<br />
`"sensors": {`<br /><br />
`{"bayside-sensors/steel-mill-siding":`<br />
`{"node-id": "bayside-sensors", "port-id": "steel-mill-siding", "description": "Steel Mill Siding",`<br />
`"reported": "thrown", "timestamp": 1590339121, `<br />
`"sensor-topic": "dt/trains/sensor/bayside-sensors/steel-mill-siding"}},`<br /><br />
`{"bayside-sensors/block-5-main":`<br />
`{"node-id": "bayside-sensors", "port-id": "block-5-main", "description": "Block 5 Main",`<br />
`"reported": "occupied", "timestamp": 1590339122, `<br />
`"sensor-topic": "dt/trains/sensor/bayside-sensors/block-5-main"}},`<br /><br />
`{"bayside-sensors/block-6-main":`<br />
`{"node-id": "bayside-sensors", "port-id": "/block-6-main", "description": "Block 6 Main",`<br />
`"reported": "entered", "identity": "1234","timestamp": 1590339123,`<br />
`"sensor-topic": "dt/trains/sensor/bayside-sensors/block-6-main"}},`<br /><br />
`{"bayside-sensors/block-7-main":`<br />
`{"node-id": "bayside-sensors", "port-id": "/block-7-main", "description": "Block 7 Main",`<br />
`"reported": "exited", "identity": "4321", "timestamp": 1590339124,`<br />
`"sensor-topic": "dt/trains/sensor/bayside-sensors/block-7-main"}},`<br /><br />
`{"bayside-sensors/block-8-main":`<br />
`{"node-id": "bayside-sensors", "port-id": "/block-8-main", "description": "Block 8 Main",`<br />
`"reported": "clear", "timestamp": 1590339125,`<br />
`"sensor-topic": "dt/trains/sensor/bayside-sensors/block-8-main"}},`<br /><br />
`{"bayside-sensors/block-9-entry":`<br />
`{"node-id": "bayside-sensors", "port-id": "/block-9-entry", "description": "Block 9 Entry",`<br />
`"reported": "detected", "identity":"0078592d5c50", "timestamp": 1590339126,`<br />
`"sensor-topic": "dt/trains/sensor/bayside-sensors/block-9-entry"}},`<br /><br />
`{"bayside-sensors/block-10-entry":`<br />
`{"node-id": "bayside-sensors", "port-id": "/block-10-entry", "description": "Block 10 Entry",`<br />
`"reported": "detected", "timestamp": 1590339127,`<br />
`"sensor-topic": "dt/trains/sensor/bayside-sensors/block-10-entry"}},`<br /><br />
`{"bayside-sensors/mqtt-dcc-command/power":`<br />
`{"node-id": "mqtt-dcc-command", "port-id": "power", "description": "Command Station Power",`<br />
`"reported": "on", "timestamp": 1590339128,`<br />
`"sensor-topic": "dt/trains/sensor/mqtt-dcc-command/power"}},`<br /><br />
 `}}}}`<br />

