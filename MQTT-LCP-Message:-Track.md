# MQTT-LCP Message: Track

## Track Message

The "TRACK" message is used to request that the command station turn track power on / off. The standard req/res message protocol is followed.  After the response is published, a "SENSOR" message should also be published.

Topic: `cmd/trains/switch/harris-1/siding-north-east/req`<br />
Body:`{"switch": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139", "node-id": "throttle-1", "port-id": "siding-north-east", "res-topic": "cmd/trains/throttle/throttle1/res", "state": {"desired": "close"}}}`<br />

Topic: `cmd/trains/throttle/throttle1/res`<br />
Body: `{"switch": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139", "node-id": "harris-1", "port-id": "siding-north-east", "state": {"desired": "close", "reported": "closed"}}}`<br />

Topic: `dt/trains/sensor/harris-1/siding-north-east`<br />
Body: `{"signal": {"version": "1.0", "timestamp": 1590344126, "session-id": "dt:1590344126", "node-id": "harris-1", "port-id": "siding-north-east", "state": {"reported": "closed"}}}`<br />
