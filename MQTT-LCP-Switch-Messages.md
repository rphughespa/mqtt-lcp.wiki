# MQTT-LCP Switch Messages
## Switch Message

The "SWITCH" class of messages is generally used to control model railroad turnouts.  However, the message can also be applied to many type of binary, on/off, devices like lighting or animation.

A slight extension also allows the "SWITCH" message to be used for the control of turntables.

Another enstension of the "SWITCH" message is used to control track power.  Sending a "SWITCH" message to "port-id" : "power" on the command station will turn on the track power.

To request that a layout item be changed, publish a "SWITCH' request message.  The action requested in noted in the "state" tag. The action is designated as "desired".  When the action request is processed a "SWITCH" response is returned.  The state of the response has both the "desired" and "reported" (before and after).

Although the "SWITCH" requests are usually used to operate a turnout they can also be used to manipulate other binary type devices like light bulbs.  To that end, the "desired" state can consist of a number of synonym pairs:

* open / close
* throw / close
* on / off
* activate / deactivate
* 1 / 0

If an error is detected, the response should show "error" as the reported state and a metadata tag call "message" should contain the explanation of the error. 

When addressing turntable movement requests, the state requested should contain a "track" entry and an "end" entry to designate "head" or "tail" alignment.

When the request action has been completed, a "STATUS" "dt" data type message should be published.  If the device being manipulated has attached sensors (microswitches on a solinoid or slow motion switch machine) and these sensors are monitored by an MQTT-LCP node, this node should publish the "SENSOR" message.  If that is not the case, the node that acted on the device should publish the "SENSOR" message.

Some commands might take some time to complete. For example moving a turntable or a servo could take several seconds.  In these cases it is recommended that a “SENSOR” message with a “STATUS” of “inconsistent” be published before the start of the movement. That would be followed by the usual end of operation “SENSOR” message after the motion stops.

Some Examples:

Request a turnout be closed:<br />
Topic: `cmd/trains/switch/bayside-switches/siding-north-east/req`<br />
Body:`{"switch": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />'
`"respond-to": "cmd/trains/node/desktop-throttle/res",`<br />
`"node-id": "desktop-throttle", "port-id": "siding-north-east",`<br />
`"state": {"desired": "close"}}}`<br />

If a long operation is anticipated, send an “inconsistent” message:<br />
Topic: `dt/trains/sensor/bayside-switches/siding-north-east`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590344126, "session-id": "dt:1590344126",`<br />
`"node-id": "bayside-switches", "port-id": "siding-north-east", `<br />
`"state": {"reported": "inconsistent"}}}`<br />  

Response to a close request:<br />
Topic: `cmd/trains/node/desktop-throttle/res`<br />
Body: `{"switch": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139",`<br />
`"node-id": "bayside-switches", "port-id": "siding-north-east", `<br />
`"state": {"desired": "close", "reported": "closed"}}}`<br />

> Note: The "reported" state should be the past tense, if possible, of the "desired" state.

Error Response to a close request:<br />
Topic: `cmd/trains/node/desktop-throttle/res`<br />
Body: `{"switch": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139",`<br />
`"node-id": "bayside", "port-id": "siding-north-east", `<br />
`"state": {"desired": "close", "reported": "error"},`<br />
`"metadata":{"message":"motor not responding"}}}`<br />

Status published the turnout was closed:<br />
Topic: `dt/trains/sensor/bayside/siding-north-east`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590344126, "session-id": "dt:1590344126",`<br />
`"node-id": "bayside", "port-id": "siding-north-east", `<br />
`"state": {"reported": "closed"}}}`<br />  

> A switch's state is manipulated by "SWITCH" command requests and responses.  However, the status of a switch is reported via "SENSOR" data messages.

Rotate the head of a turntable to track 12:<br />
Topic: `cmd/trains/switch/bayside/roundhouse/req`<br />
Body:`{"switch": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/throttle1/res", `<br />
`"node-id": "desktop-throttle", "port-id": "roundhouse",`<br />
`"state": {"desired": {"end":"head", "track":12}}}}`<br /> 


