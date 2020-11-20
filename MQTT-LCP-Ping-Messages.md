# MQTT-LCP Ping Messages

## Ping Message

The "PING" message is published periodically (every few seconds) from each MQTT-LCP node application. The purpose of the message is to notify other interested nodes that the publishing node is running.  This information can be used in a dashboard type application that shows the "health" of the nodes on the network.

An example:

Topic: `dt/trains/ping/bayside-switches`<br />
Body: `{"ping": {"version": "1.0", "timestamp": 1590338760, "session-id": "dt:1590338760",`<br />
`"node-id": "bayside-switches",`<br />
`"state": {"reported": "ping"}}}`<br />

