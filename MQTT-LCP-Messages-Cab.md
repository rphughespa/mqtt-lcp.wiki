# MQTT-LCP Messages Cab
## Cab Messages

CAB messages are used by throttles to pass requests to the command center.  It is assumed the actual physical command center is attached to a node application, a dcc-bridge, that is part of the MQTT-LCP network.

The throttles themself could be a native MQTT-LCP nodes or they could be physical devices attached to other bus technologies. In the case of the latter, the other bus must be connected to the MQTT-LCP network via a bridge node application: WiThrottle bridge, Loconet bridge, etc. The discussion of the conversion of Loconet or WiThrottle commands to/from MQTT-LCP can be found on the pages for those bridge applications. 

Since we have processing happening at both the throttle end and at the command center end, the CAB messages are rather simple.  Basically, a throttle "acquires" one or more locos. Then the throttle send command to move the loco(s) forward or backwards at a certain speed step.  Optionally, the loco(s) can be commanded to execute one or more of its build-in functions.

> Please note the lack of commands to activate dcc stationary decoders to throw/close turnouts.  If a command station is to control stationary decoders the dcc bridge node connected to the command station would subscribe to "SWITCH" type messages.  That way all switches, whether stationary decoder connected or connected directly to a node would be controlled the same way.      
 