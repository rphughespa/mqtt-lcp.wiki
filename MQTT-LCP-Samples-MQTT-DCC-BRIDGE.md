# MQTT-LCP Samples MQTT-DCC-BRIDGE
## MQTT-DCC-BRIDGE

The MQTT-DCC-BRIDGE application is the interface to a dcc command station running the DCC++ base station program. 

### MQTT Messaging

On the MQTT side of the node, three classes of messages are processed:

*  TRACK messsages
*  SWITCH Messages
*  CAB messages

#### TRACK Messages

The TRACK messages are used to control power to the track.  The power can be turned on or off via messaging.  The current state of the power can be reported via message request.

### SWITCH Messages

Switch devices connected to accessory dcc decoders.  Standard MQTT-LCP SWITCH messaging is applied to move the switch on/off, open/close, throw/close.

### CAB Messages

The heart of the node involes controlling locos on the track.  Various CAB messages are used in these processes.

How a state request actually acts on a given switch should be configurable.  For example, a "throw" request may move one servo clockwise, while another needs to move counter-clockwise.

### Command: Request / Response Messages
The messaging to the MQTT-SWITCH application should be standard command request/response pairs.

The new state of the device being requested is noted in the "desired" tag in the request message.  The resultant state is noted in the "reported" tag in the response message.

The MQTT-SWITCH application considers the "desired" state of "open", "on", and "throw" as synonyms.  "Close", "off" are also synonyms. However, the "reported" state should match the "desired" state:

* _Desired_ : _Reported_
* open : opened
* close : closed
* on : on
* off : off
* throw : thrown

### Data Messages

In addition to processing command message pairs, the MQTT-SWITCH application also publishes out data ("dta/...") messages.  There may be one or two data messages published per command pair messages processed.

If a device can have it state changed quickly, then a single data message is published indicating the same "reported" value as contained in the response message. But, if the state of the device take a while to change, a stall motor or servo attached to a turnout, then another data message is needed. This second data message will report "inconsistent" as the state of the switch.  This message is sent BEFORE the slow operation starts.  When the operation is finished, the the standard data message is send.
 
### Message Sequences

#### Simple, quick reacting switch:
* ---> Command request
* ... Move switch
* <--- Command response
* <--- Data reported, final

#### Slow device
* ---> Command request
* <--- Data reported, inconsistent
* ... Start switch movement
* ... Motion finished
* <--- Command response
* <--- Data reported, final

