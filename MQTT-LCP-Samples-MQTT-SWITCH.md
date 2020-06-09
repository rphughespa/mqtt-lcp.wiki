# MQTT-LCP Samples MQTT-SWITCH
## MQTT-SWITCH

The MQTT-SWITCH application is the interface to hardware devices that have simple binary states.  On/off. open/close, throw/close.



How a state request actually acts on a given switch should be configurable.  For example, a "throw" request may move one servo clockwise, while another needs to move counter-clockwise.

The messaging to the MQTT-SWITCH application should be standard command request/response pairs.

The new state of the device being requested is noted in the "desired" tag in the request message.  The resultant state is noted in the "reported" tag in the response message.

The MQTT-SWITCH application considers the "desired" state of "open", "on", and "throw" as synonyms.  "Close", "off" are also synonyms. However, the "reported" state should match the "desired" state:

* _Desired_ : _Reported_
* open : opened
* close : closed
* on : on
* off : off
* throw : thrown

