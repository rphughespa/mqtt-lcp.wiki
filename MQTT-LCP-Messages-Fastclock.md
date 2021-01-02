# MQTT-LCP Fastclock Messages

## Fastclock Message

The "FASTCLOCK" messages are published to allow nodes to synchronize their clocks, both realtime and fast time. The time data is contained within the metadata tag. There is a "current" (real) time data area and a "fastclock" data area for the fast time. Additionally, the fast to real time data update ratio is published.

Since the fastclock can be paused, the "state" tag reports whether the fast clock is running, "run", or stopped, "paused".

Example:

Topic: `dt/trains/fastclock/mqtt-registry/fastclock/req`<br />
Body: `{"fastclock": {"version": "1.0", "timestamp": 1590338228, "session-id": "dt1590338228",`<br />
`"node-id:": "mqtt-registry","port-id":"fastclock",`<br />
`"state": {"reported": "run"},`<br />
`"metadata": {"fastclock": {`<br />
`"current": {"epoch": 1605207418, "datetime": "2020-11-12T13:56:58"},`<br />
`"fastclock":{"epoch": 1605213628, "datetime": "2020-11-12T15:40:28"},`<br />
`"ratio": 4}}}}`<br />

The fastclock can be stopped and reset (set to current time) via command request sent to the publishing node, usually a node like the registry:

Stop the Fastclock:

Topic: `cmd/trains/fastclock/mqtt-registry/fastclock/req`<br />
Body: `{"fastclock": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/res",`<br />
`"node-id": "mqtt-registry", "port-id": "fastclock",`<br />
`"state": {"desired": "pause"}}}`<br />

Restart the Fastclock:

Topic : `cmd/trains/fastclock/mqtt-registry/fastclock/req`<br />
Body: `{"fastclock": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/res",`<br />
`"node-id": "mqtt-registry", "port-id": "fastclock",`<br />
`"state": {"desired": "run"}}}`<br />

Reset the Fastclock:

Topic : `cmd/trains/fastclock/mqtt-registry/fastclock/req`<br />
Body: `{"fastclock": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/res",`<br />
`"node-id": "mqtt-registry", "port-id": "fastclock",`<br />
`"state": {"desired": "reset"}}}`<br />
