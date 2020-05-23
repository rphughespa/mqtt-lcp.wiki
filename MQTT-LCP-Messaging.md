# MQTT-LCP Messaging

## Topics

The topics use in MQTT-LCP follow a simple multi-level pattern:

"msg-type/trains/topic-type/node/port"

* msg-type: Since MQTT-LCP follows the pattern recommended in the AWS
  - "cmd": a message requesting an action or a response to a request for an action
  - "dta": a message containing data that may be of interest to other MQTT-LCP nodes
* "trains" : All MQTT-LCP topics have "trains" as their second level topic.
* topic_type: The type of message:
  - "node" - a message to a specific MQTT-LCP node application, used in "res" type messages
  - "ping" - a message published by all MQTT-LCP node periodically
  - "sensor" - a message published containing data from a sensor
  - "track" - a message published to control tack power
  - "cab" - a message published to control a loco direction/speed/functions
  - "switches" - a message to control a binary device like a turnout or a light bulb
  - "turnout" - message about control of a turnout