# MQTT-LCP Messages Signal
## Signal Messages

"SIGNAL" messages are used to control railroad signal devices. The "state" parameter in the request body indicates the desired aspect of the signal.  A simply "off/clear/approach/stop" set of aspect can be used or a more complicated set uses "rule-24/rule-32", etc can be used.

Request a signal be set to "approach":
Topic: cmd/trains/signal/harris-1/block-2-entry/req
Body:{"switch": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139", "node-id": "throttle-1", "port-id": "block-2-entry", "res-topic": "cmd/trains/node/throttle1/res", "state": {"desired": "approach"}}}

Response to a "approach request:
Topic: cmd/trains/node/throttle1/res
Body: {"switch": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139", "node-id": "harris-1", "port-id": "block-2-entry", "state": {"desired": "approach", "reported": "approach"}}}

Status published after signal changed:
Topic: dt/trains/sensor/harris-1/block-2-entry
Body: {"sensor": {"version": "1.0", "timestamp": 1590344126, "session-id": "dt:1590344126", "node-id": "harris-1", "port-id": "block-2-entry", "state": {"reported": "approach"}}}

    A signal's state is manipulated by "SIGNAL" command requests and responses. However, the status of a signal is reported via "SENSOR" data messages.
