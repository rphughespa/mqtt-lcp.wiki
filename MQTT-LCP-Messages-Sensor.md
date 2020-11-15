# MQTT-LCP Messages Sensor

## Sensor Message

One of the most important aspects of using computers to control a model railroad is to be able to "read" the layout.  Is the steel mill turnout thrown or closed?  Is the signal at the entry of block 5 clear or approach? Is a block 5 clear or occupied? What is the id of the loco that just entered block 5?

To answer these question many devices have been build that create electrical signals that represent the state of a part of the layout.  The MQTT-LCP sensor message is designed so we can translate these electrical signals into data that can be shared with nodes on the layout.

The basic sensor message is very simple. It is a "data" message that reports it data in the "state" tag of the body. The identity of the item being reported is encoded in the "node" and "port" tags. It should always be published whenever some state has changed.

Examples:

Switch:<br />
Topic: `dt/trains/sensor/bayside-sensors/steel-mill-siding`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121",`<br />
`"node-id": "bayside-sensors", "port-id": "steel-mill-siding",`<br />
`"state": {"reported": "thrown"}}}`<br />

Simple Block Detector:<br />
Topic: `dt/trains/sensor/bayside-sensors/block-5-main`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121",`<br />
`"node-id": "bayside-sensors", "port-id": "block-5-main",`<br />
`"state": {"reported": "occupied"}}}
`<br />

Railcom Block Detector:<br />
TopRailcom Block Detector:<br />
Topic: `dt/trains/sensor/bayside-sensors/block-5-main`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121",`<br />
`"node-id": "bayside-sensord", "port-id": "block-5-main", identity":"1234",`<br />
`"state": {"reported": "entered"},`<br /> 
`"metadata": {"type": "ic: `dt/trains/sensor/bayside-sensors/block-5-main`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121",`<br />
`"node-id": "bayside-sensord", "port-id": "block-5-main", identity":"1234",`<br />
`"state": {"reported": "entered"},`<br /> 
`"metadata": {"type": "railcom"}}}`<br />

Transponding Block Detector:<br />
Topic: `dt/trains/sensor/mqtt-rfid2/block-5-main`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121", "node-id": "mqtt-rfid2", "port-id": "block-5-main", "state": {"reported": "entere"}, , "metadata": {"type": "transponding"}}}
`<br />

Block Detector, Clear:<br />
Topic: `dt/trains/sensor/mqtt-rfid2/block-5-main`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121", "node-id": "mqtt-rfid2", "port-id": "block-5-main", "state": {"reported": "clear"}}}
`<br />

Spot Detector, RFID:<br />
Topic: `dt/trains/sensor/mqtt-rfid2/block-5-entry`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121", "node-id": "mqtt-rfid2", "port-id": "block-5-entry", "state": {"reported": "0078592d5c50"}, "metadata": {"type": "rfid"}}}
`<br /> 

Spot Detector IR, reed switch:<br />
Topic: `dt/trains/sensor/mqtt-rfid2/block-5-entry`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121", "node-id": "mqtt-rfid2", "port-id": "block-5-entry", "state": {"reported": "detected"}}}
`<br /> 

Command station track power:<br />
Topic: `dt/trains/sensor/mqtt-dcc-bridge/track`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121", "node-id": "mqtt-rfid2", "port-id": "track", "state": {"reported": {"power":"off"}}`<br /> 

In addition to reporting state of stationary components of the layout, the sensor message can be used to report the state of locos.

Command station loco acquired:<br />
Topic: `dt/trains/sensor/mqtt-dcc-bridge/1234`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121", "node-id": "mqtt-dcc-bridge", "port-id": "1234", "state": {"reported": "acquired"}, “metadata”:{“dcc-address”:”1234”, “name”:”prr-gg1-green-1234”}}}
`<br /> 

Command station loco released:<br />
Topic: `dt/trains/sensor/mqtt-dcc-bridge/1234`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121", "node-id": "mqtt-dcc-bridge", "port-id": "1234", "state": {"reported": "released”}, “metadata”:{“dcc-address”:”1234”, “name”:”prr-gg1-green-1234”}}}
`<br /> 

Nodes that the "publish" sensor data message should also respond to command request for a report of the current state of the item in question.


Request for a sensor report:<br />
Topic: `cmd/trains/sensor/harris-1/siding-north-east/req`<br />
Body:`{"sensor": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139", "node-id": "throttle-1", "port-id": "siding-north-east", "res-topic": "cmd/trains/node/throttle1/res", `<br />`"state": {"desired": "report"}}}`<br />

Response to a report request:<br />
Topic: `cmd/trains/node/throttle1/res`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139", "node-id": "harris-1", "port-id": "siding-north-east", `<br />`"state": {"desired": "report", "reported": "closed"}}}`<br />

