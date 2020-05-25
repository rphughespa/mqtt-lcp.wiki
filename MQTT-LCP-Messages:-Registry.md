# MQTT-LCP Messages: Registry
## Registry Messages

The "REGISTRY" messages are intended to supply individual nodes with information they may need about the layout as a whole.  Think of the REGISTRY messages as an MQTT message equivalent to a REST interface on a web site.  Nodes will ask the registry node for information in a MQTT command request message and the the registry will respond with the information in a commnad response message.

An example exchange might be to request a list of switches(turnouts) on the layout:

> Topic : `cmd/trains/registry/mqtt-registry/report/req`<br />
> Body: `{"registry": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139", "node-id": "throttle-one", "res-topic": "cmd/trains/nodes/throttle-one/res", "state": {"desired": "report"},"metadata":{"type":"switches"}}}`<br />

The response from the registry node might be:


> Topic: `cmd/trains/nodes/throttle-one/res`<br />
> Body: `{"registry": {"version": "1.0", "timestamp": 1590444904, "session-id": "req:1577804139", "node-id": "mqtt-registry", "res-topic": "cmd/trains/nodes/throttle-one/res", "state": {"desired": "report", "reported": "report"}, "metadata": {"name": "switches", "description": "collection of switches", "items": [{"node-id": "harris01", "port-id": "siding-north-east", "description": "Siding North East", "blocks": {"entry": "north-east", "through": "north", "diverge": "siding-north"}, "messages": {"command": "cmd/trains/switch/harris01/siding-north-east", "state": "dt/trains/sensor/harris01/siding-north-east"}}, {"node-id": "harris01", "port-id": "siding-north-west", "description": "Siding North West", "blocks": {"entry": "north-west", "through": "north", "diverge": "north-siding"}, "messages": {"command": "cmd/trains/switch/harris01/siding-north-west", "state": "dt/trains/sensor/harris01/siding-north-west"}}, {"node-id": "harris01", "port-id": "siding-south-east", "description": "Siding South East", "blocks": {"entry": "south-east", "through": "south", "diverge": "siding-south"}, "messages": {"command": "cmd/trains/switch/harris01/siding-south-east", "state": "dt/trains/sensor/harris01/siding-south-east"}}, {"node-id": "harris01", "port-id": "siding-south-west", "description": "Siding South West", "blocks": {"entry": "south-west", "through": "south", "diverge": "siding-south"}, "messages": {"command": "cmd/trains/switch/harris01/siding-south-west", "state": "dt/trains/sensor/harris01/siding-south-west"}}]}}}`<br />




  