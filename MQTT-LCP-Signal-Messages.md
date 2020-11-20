# MQTT-LCP Signal Messages
## Signal Messages

"SIGNAL" messages are used to control railroad signal devices. The "state" parameter in the request body indicates the desired aspect of the signal.  A simply "off/clear/approach/stop" set of aspects can be used or a more complicated set such as "rule-24/rule-32", etc can be used.

Request a signal be set to "approach":<br />

Topic: `cmd/trains/signal/bayside-signals/block-2-entry/req`<br />
Body: `{"signal": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/res",`<br />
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

## Sensor Report for Signals

The registry subscribes to all sensor messages from signal changes and maintains an up to date list of the current signal statuses.  This list can be obtained by making a request for the sensor report from the registry.

See [Sensor Messages](MQTT-LCP-Messages-Sensor).
  
