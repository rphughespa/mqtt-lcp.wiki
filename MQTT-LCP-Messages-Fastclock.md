# MQTT-LCP Fastclock Messages

## Fastclock Message

The "PING" message is published periodically (every few seconds) from each MQTT-LCP node application. The purpose of the message is to notify other interested nodes that this node is running.  This information can be used in a dashboard type application that shows the "health" of the nodes on the network.

An example:

Topic: `dt/trains/ping/mqtt-broker-supervisor`<br />
Body: `{"ping": {"version": "1.0", "timestamp": 1590338760, "session-id": "dt:1590338760", "node-id": "mqtt-broker-supervisor", "state": {"reported": "ping"}}}
`<br />

