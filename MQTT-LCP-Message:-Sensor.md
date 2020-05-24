# MQTT-LCP Message: Sensor

## Sensor Message

One of the most important aspects of using computers to control a model railroad is to be able to "read" the layout.  Is the steel mill turnout thrown or closed?  Is the signal at the entry of block 5 clear or approach? Is a block 5 clear or occupied? What is the id of the loco that just entered block 5?

To answer these question many devices have been build that create electrical signals that represent the state of a part of the layout.  The MQTT-LCP sensor message is designed so we can translate these electrical signals into data that can be shared with nodes on the layout.

The basic sensor message is very simple. It is a "dta" message that reports it data in the "state" tag of the body. The identity of the item being reported is encoded in the "node" and "port" tags.

Examples:

Switch:
Topic: `dt/trains/sensor/mqtt-rfid2/steel-mill-siding`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121", "node-id": "mqtt-rfid2", "port-id": "steel-mill-siding", "state": {"reported": "thrown"}}}
`<br />

Simple Block Detector:
Topic: `dt/trains/sensor/mqtt-rfid2/block-5-main`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121", "node-id": "mqtt-rfid2", "port-id": "block-5-main", "state": {"reported": "occupied"}}}
`<br />

Railcom Block Detector:
Topic: `dt/trains/sensor/mqtt-rfid2/block-5-main`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121", "node-id": "mqtt-rfid2", "port-id": "block-5-main", "state": {"reported": "9876"}, , "metadata": {"type": "railcom"}}}
`<br />

Transponding Block Detector:
Topic: `dt/trains/sensor/mqtt-rfid2/block-5-main`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121", "node-id": "mqtt-rfid2", "port-id": "block-5-main", "state": {"reported": "9876"}, , "metadata": {"type": "transponding"}}}
`<br />

Block Detector, Clear:
Topic: `dt/trains/sensor/mqtt-rfid2/block-5-main`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121", "node-id": "mqtt-rfid2", "port-id": "block-5-main", "state": {"reported": "clear"}}}
`<br />

Spot Detector, RFID:
Topic: `dt/trains/sensor/mqtt-rfid2/block-5-entry`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121", "node-id": "mqtt-rfid2", "port-id": "block-5-entry", "state": {"reported": "0078592d5c50"}, "metadata": {"type": "rfid"}}}
`<br /> 

Spot Detector IR, reed switch:
Topic: `dt/trains/sensor/mqtt-rfid2/block-5-entry`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121", "node-id": "mqtt-rfid2", "port-id": "block-5-entry", "state": {"reported": "detected"}}}
`<br /> 
