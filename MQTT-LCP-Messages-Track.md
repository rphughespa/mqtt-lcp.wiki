# MQTT-LCP Messages Track

## Track Message

The "TRACK" message is used to request that the command station turn track power on / off. The standard req/res message protocol is followed.  After the response is published, a "SENSOR" message should also be published.

A report of the command station status can also be requested.

Some Examples:

Request to turn track power on:<br />
Topic: `cmd/trains/track/mqtt-dcc-bridge/track/req`<br />
Body:`{"track”: {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139", "node-id": "throttle-1", "port-id": "track", "res-topic": "cmd/trains/node/throttle1/res", `<br />`"state": {"desired": "on"}, `<br />`"metadata":{"type":"power"}}}`<br />

Response to track power on:<br />
Topic: `cmd/trains/node/throttle1/res`<br />
Body: `{"track”: {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139", "node-id": "mqtt-dcc-bridge", "port-id": "track", `<br />`"state": {"desired": "on", "reported": "on"}, `<br />`"metadata":{"type":"power"}}}`<br />

Error Response to a power on request:<br />
Topic: `cmd/trains/node/throttle1/res`<br />
Body: `{"track": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139", "node-id": "mqtt-lcp-bridge", "port-id": "track", `<br />`"state": {"desired": "on", "reported": "error"}, `<br />`"metadata":{“type”:”power”, “message":"command station not responding"}}}`<br />

Status published after power was turned on:<br />
Topic: `dt/trains/sensor/mqtt-dcc-bridge/track`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590344126, "session-id": "dt:1590344126", "node-id": "mqtt-dcc-bridge", "port-id": "track", `<br />`"state": {"reported": "on"}, `<br />`"metadata":{"type":"power"}}}`<br />  

Request to report command station status:<br />
Topic: `cmd/trains/sensor/mqtt-dcc-bridge/track/req`<br />
Body:`{"sensor”: {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139", "node-id": "throttle-1", "port-id": "track", "res-topic": "cmd/trains/node/throttle1/res", `<br />`"state": {"desired": "report”}, "metadata":{"type":"power"}}}`<br />

Response to Report request:<br />
Topic: `cmd/trains/node/throttle1/res`<br />
Body: `{"sensor”: {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139", "node-id": "mqtt-dcc-bridge", "port-id": "track", `<br />`"state": {"desired": "report, "reported": "report}, `<br />`"metadata":{“power":”on”}, "metadata":{"type":"power"}}}`<br />

