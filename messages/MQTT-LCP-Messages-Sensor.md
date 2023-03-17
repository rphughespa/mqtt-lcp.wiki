# MQTT-LCP Sensor Messages

## Sensor Message

One of the most important aspects of using computers to control a model railroad is to be able to "read" the layout.  Is the steel mill turnout thrown or closed?  Is the signal at the entry of block 5 clear or approach? Is a block 5 clear or occupied? What is the id of the loco that just entered block 5?

To answer these question many devices have been build that create electrical signals that represent the state of a part of the layout.  The MQTT-LCP sensor message is designed so we can translate these electrical signals into data that can be shared with nodes on the layout.

The basic sensor message is very simple. It is a "dt" message that reports it data in the "state" tag of the body. The identity of the item being reported is encoded in the "node" and "port" tags. It should always be published whenever some state has changed.

> Note, it is recommended that some nodes like a Railcom or Transponder detector node issue two sensor messages for one event.  For example, when a railcom equiped loco enters a block monitored by a Railcom detector, that node should issue a stardard "block" type sensor message with a state of "occupied".  The node should also issue a "railcom" sensor message with the state of "entered" and including the loco id of the loco involved. 

Examples:

Switch:<br />
Topic: `dt/trains/sensor/bayside-tower/steel-mill-siding`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121",`<br />
`"node-id": "bayside-tower", "port-id": "steel-mill-siding",`<br />
`"state": {"reported":"thrown"}}}`<br />

Spot Detector: IR, reed switch, etc:<br />
Topic: `dt/mqtt-lcp/sensor/bayside-tower/block-5-entry`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121",`<br />
`"node-id": "bayside-tower", "port-id": "block-5-entry",`<br />
`"state": "detected"}}`<br /> 

## Block Messages
There some sensor messages are specialized report the state of blocks: occupied, clear

Simple Block Detector:<br />
Topic: `dt/trains/block/bayside-tower/block-5-main`<br />
Body: `{"block": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121",`<br />
`"node-id": "bayside-tower", "port-id": "block-5-main",`<br />
`"state": {"reported":"occupied"}}`<br />


### Railcom Messages
Railcom messages report that a loco has been identified as entering or exiting a block:

Railcom Block Detector:<br />
Topic: `dt/trains/locator/bayside-tower/block-5-main`<br />
Body: `{"locator": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121",`<br />
`"node-id": "bayside-tower", "port-id": "block-5-main", "loco-id":1234,`<br >
`"state": {"reported":"entered"},"metadata": {"type": "railcom"}}}`<br />

Transponding Block Detector:<br />
Topic: `dt/trains/locator/bayside-tower/block-5-main`<br />
Body: `{"locator": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121",`<br />
`"node-id": "bayside-tower", "port-id": "block-5-main", "loco-id":"1234",`<br />
`"state": {"reported":"entered"} , "metadata": {"type": "transponding"}}}`<br />

### RFID Messages
RFID messages are also reported as locators.  However they report detected as opposed entered, exited:

Spot Detector, RFID:<br />
Topic: `dt/mqtt-lcp/locator/bayside-tower/block-5-entry`<br />
Body: `{"locator": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121",`<br />
`"node-id": "bayside-tower", "port-id": "block-5-entry", "loco-id":"1234",`<br />
`"state": {"reported":"detected"}, "metadata": {"type": "rfid","identity": "987654331"}}}`<br /> 


### Track Power Messages
The command station should report the state of track power as sensor data messages:

Command station track power:<br />
Topic: `dt/mqtt-lcp/sensor/mqtt-dcc-command/power`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121",`<br />
`"node-id": "mqtt-dcc-command", "port-id": "power",`<br />
`"state": {"reported":"off"}}}}}`<br /> 


Nodes that the "publish" sensor data message should also respond to command request for a report of the current state of the item in question.

Request for a sensor report:<br />
Topic: `cmd/mqtt-lcp/sensor/bayside-tower/siding-north-east/req`<br />
Body:`{"switch": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"res-topic": "cmd/mqtt-lcp/node/desktop-throttle/res", `<br />
`"node-id": "bayside-tower", "port-id": "siding-north-east",`<br />
`"state": {"desired":"report"}}}`<br />

Response to a report request:<br />
Topic: `cmd/mqtt-lcp/node/desktop-throttle/res`<br />
Body: `{"switch": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139",`<br />
`"node-id": "bayside-tower", "port-id": "siding-north-east", `<br />
`"state": {"desired":"report", "reported:"closed"}}`<br />

