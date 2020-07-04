# MQTT-LCP Samples MQTT-DCC-BRIDGE
## MQTT-DCC-BRIDGE

The MQTT-DCC-BRIDGE application is the interface to a DCC command station running the DCC++ base station program. The node translate MQTT messages into commands for the DCC++ command station.

[[https://github.com/rphughespa/mqtt-lcp/blob/master/images/mqtt-dcc-bridge.png|alt=mqtt-dcc-bridge]]

MQTT-DCC_BRIDGE supports:

*  Control track power
*  Multiple throttle connections
*  Each throttle can control multiple sets (CABs) of locos
*  Single locos or consists
*  STEAL and SHARE locos
*  Loco functions 0-28 supported
*  Control dcc accessory decoders

### MQTT Messaging

On the MQTT side of the node, three classes of messages are processed:

*  TRACK messages
*  SWITCH Messages
*  CAB messages

#### TRACK Messages

The TRACK messages are used to control power to the track.  The power can be turned on or off via messaging.  The current state of the power can be reported via request/response message pairs.

### SWITCH Messages

Switch message allow devices connected to accessory dcc decoders to be manipulated.  Standard MQTT-LCP SWITCH messaging is utilized to move switches on/off, open/close, throw/close.

### CAB Messages

The heart of the node involves controlling locos on the track.  Various CAB messages are used in these processes.

A throttle must first connect to the node via a CONNECT message.  Once connected, the throttle can establish one or more CABS.  

A CAB is a single loco or a group of locos (consist) that are manipulated together. CABs are established via an ACQUIRE request.  If the locos being requested are not currently in use by another CAB, the acquire is granted.  If any of the locos are not available, a BUSY response will be returned.  Throttles can respond to BUSY response with either a STEAL of the locos or a SHARE.

A STEAL request removes control of the locos from the current owning throttle and places them under control of the new throttle.

A SHARE request allows more than one throttle to manipulate and or monitor the same locos.

When either a STEAL or SHARE request is executed the original owning throttle is notified of the change.

CAB messages are also used to move locos.  A movement request set the speed and direction of the loco.  Speed may be 0-128.  A speed of -1 is an emergency stop.  Movement can be FORWARD or REVERSE.

Cab messages are also used to turn loco functions (0-28) on or off.




