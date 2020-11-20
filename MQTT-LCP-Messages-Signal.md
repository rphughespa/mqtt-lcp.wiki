# MQTT-LCP Messages Signal
## Signal Messages

"SIGNAL" messages are used to control railroad signal devices. The "state" parameter in the request body indicates the desired aspect of the signal.  A simply "off/clear/approach/stop" set of aspects can be used or a more complicated set such as "rule-24/rule-32", etc can be used.

Request a signal be set to "approach":<br />

Topic: `cmd/trains/signal/bayside-signals/block-2-entry/req`<br />
Body: `{"signal": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"res-topic": "cmd/trains/node/desktop-throttle/res",`<br />
`"node-id": "bayside-signals", "port-id": "block-2-entry",`<br />
`"state": {"desired": "approach"}}}`<br />

Response to a "approach request:<br />

Topic: `cmd/trains/node/desktop-throttle/res`<br />
Body: `{"signal": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139",`<br />
`"node-id": "harris-1", "port-id": "block-2-entry",`<br />
`"state": {"desired": "approach", "reported": "approach"}}}`<br />

Status published after signal changed:<br />

Topic: `dt/trains/sensor/bayside-signals/block-2-entry`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590344126, "session-id": "dt:1590344126",`<br />
`"node-id": "harris-1", "port-id": "block-2-entry",`<br />
`"state": {"reported": "approach"}}}`<br />

> A signal's state is manipulated by "SIGNAL" command requests and responses. However, the status of a signal is reported via "SENSOR" data messages.

## Sensor Report

The registry subscribes to all sensor messages from signals changes and maintains an up to date list of the current signal statuses.  This list can be obtained by making a request for the sensor report from the registry.
  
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
