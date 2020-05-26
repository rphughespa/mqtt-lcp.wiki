# MQTT-LCP Messages Cab
## Cab Messages

CAB messages are used by throttles to pass requests to the command center.  It is assumed the actual physical command center is attached to a node application, a dcc-bridge, that is part of the MQTT-LCP network.

The throttles themself could be a native MQTT-LCP nodes or they could be physical devices attached to other bus technologies. In the case of the latter, the other bus must be connected to the MQTT-LCP network via a bridge node application: WiThrottle bridge, Loconet bridge, etc. The discussion of the conversion of Loconet or WiThrottle commands to/from MQTT-LCP can be found on the pages for those bridge applications. 

Since we have processing happening at both the throttle end and at the command center end, the CAB messages are rather simple.  Basically, a throttle "acquires" one or more locos. Then the throttle send command to move the loco(s) forward or backwards at a certain speed step.  Optionally, the loco(s) can be commanded to execute one or more of its build-in functions.

> Please note the lack of commands to activate dcc stationary decoders to throw/close turnouts.  If a command station is to control stationary decoders the dcc bridge node connected to the command station would subscribe to "SWITCH" type messages.  That way all switches, whether stationary decoder connected or connected directly to a node would be controlled the same way.      

## Acquire / Release Locos

To acquire, reserve, a loco for its use, the throttle node will send a request to the command center bridge app:

Topic: `cmd/trains/cab/mqtt-dcc-bridge/1234`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139", "node-id": "throttle-1", "port-id": "1234", "res-topic": "cmd/trains/node/throttle-1/res", "state": {"desired": "acquire"}, `<br />`metadata:{"dcc-id":"1234, "name":"prr-gg1-green-1234"}}}`<br />

Topic: `cmd/trains/node/throttle-1/res`<br />
Body: `{"cab": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139", "node-id": "mqtt-dcc-bridge", "port-id": "1234", "state": {"desired": "acquire", "reported": "acquired"},`<br />`metadata:{"dcc-address":"1234, "name":"prr-gg1-green-1234"}}}`<br />

> The "port" used for a loco can be either its dcc address, "1234" or its name in the roster, "prr-gg1-green-1234".  Using loco names in MQTT topics mandates they conform to MQTT naming rules (lowercase a-z, 0-9, and hyphen). Both dcc address and roster name should appear in the metatdata

Topic: `dt/trains/sensor/mqtt-dcc-bridge/1234`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590344126, "session-id": "dt:1590344126", "node-id": "mqtt-dcc-bridge", "port-id": "1234", "state": {"reported": "acquired"}, `<br />`metadata:{"dcc-address":"1234, "name":"prr-gg1-green-1234", "throttle":"throttle-1"}}}`<br />

> A SENSOR message is only published when a loco is acquired and released.  It not published on other cab requests.
