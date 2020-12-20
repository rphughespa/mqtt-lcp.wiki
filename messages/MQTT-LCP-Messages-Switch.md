# MQTT-LCP Switch Messages
## Switch Message

The "SWITCH" class of messages is generally used to control model railroad turnouts.  However, the message can also be applied to many type of binary, on/off, devices like lighting or animation.

A slight extension also allows the "SWITCH" message to be used for the control of turntables.

To request that a layout item be changed, a "SWITCH' request message.  The action requested in noted in the "state" tag. The action is designated as "desired".  When the action request is processed a "SWITCH" response is returned.  The state of the response has both the "desired" and "reported" (before and after).

If an error is detected, the response should show "error" as the reported state and a metadata tag call "message" should contain the explanation of the error. 

When addressing turntable movement requests, the state requested should contain a "track" entry and an "end" entry to designate "head" or "tail" alignment.

When the request action has been completed, a "SENSOR" data type message should be published.  If the device being manipulated has attached sensors (microswitches on a solinoid or slow motion switch machine) and these sensors are monitored by a diferent MQTT-LCP node, this other node should publish the "SENSOR" message.  If that is not the case, the node that acted on the device should publish the "SENSOR" message.

Some commands might take some time to complete. For example moving a turntable or a servo could take several seconds.  In these cases it is recommended that a “SENSOR” message with a “STATUS” of “inconsistent” be published before the start of the movement. That would be followed by the usual end of operation “SENSOR” message after the motion stops.

### Some Examples:

Request a turnout be closed:<br />
Topic: `cmd/trains/switch/bayside-switches/siding-north-east/req`<br />
Body:`{"switch": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"res-topic": "cmd/trains/node/desktop-throttle/res",`<br />
`"node-id": "bayside-switches", "port-id": "siding-north-east",`<br />
`"state": {"desired": "close"}}}`<br />

Response to a turnout close request:<br />
Topic: `cmd/trains/node/desktop-throttle/res`<br />
Body:`{"switch": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"node-id": "bayside-switches", "port-id": "siding-north-east",`<br />
`"state": {"desired": "close", "reported":"closed"}}}`<br />

Data message published after switch changed:
Topic: `dt/trains/sensor/bayside-switches/siding-north-east`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590344126, "session-id": "dt:1590344126",`<br />
`"node-id": "bayside-switches", "port-id": "siding-north-east", `<br />
`"state": {"reported": "closed"}}}`<br />  

If a long operation is anticipated (eg. moving a stall motor or servo) send an “inconsistent” data sensor message before the movement starts:<br />
Topic: `dt/trains/sensor/bayside-switches/siding-north-east`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590344126, "session-id": "dt:1590344126",`<br />
`"node-id": "bayside-switches", "port-id": "siding-north-east", `<br />
`"state": {"reported": "inconsistent"}}}`<br />  

Error Response to a close request:<br />
Topic: `cmd/trains/node/desktop-throttle/res`<br />
Body: `{"switch": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139",`<br />
`"node-id": "harris-1", "port-id": "siding-north-east", `<br />
`"state": {"desired": "close", "reported": "error"}, "metadata":{"message":"motor not responding"}}}`<br />

> A switch's state is manipulated by "SWITCH" command requests and responses.  However, the status of a switch is reported via "SENSOR" data messages.

Turntables are handled as an extension to the binary state switch messaging.

Request to rotate the head of a turntable to track 12:<br />
Topic: `cmd/trains/switch/bayside-tower/turntable/req`<br />
Body:`{"switch": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"res-topic": "cmd/trains/node/desktop-throttle/res", `<br />
`"node-id": "bayside-tower", "port-id": "turntable",`<br />
`"state": {"desired": {"track":"12", "end":"head"}}}}`<br /> 


