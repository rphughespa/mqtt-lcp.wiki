# MQTT-LCP Messaging

## Message Types

There are two basic types of messages in MQTT-LCP: "command" and "data".

The "data" type messages report to other nodes on the layout the state of "something". The data messages are intended to be one-to-many.  One node informing any number of other nodes about the state of something of interest.  

The "something" could be a signal: "signal 123 is now approach".  Or it could be a turnout: "turnout 123 has been closed". Or it could be a loco: "loco 123 is now at speed step 32".

The "something" could also be a "ping" message proclaiming that the node is alive and running well. Or a "fastclock" message that nodes can consume to synchronize times across the layout.

The other broad class of messages are "commands".  These messages are intended to be one-to-one type messages. One node commands another node to perform an operation. "Set signal 123 to approach".  The subscribing node processes the command request and publishes a response. "Signal 123 has been set to approach". 

Whether a "command" message is a request or response is indicated by the last term of the topic: 
* "cmd/.../.../.../req" - command request
* "cmd/.../.../.../res" - command response

Note: Since MQTT topics are being used to control message flow, the requesting node does not really know which actual node will respond to the command request. Any physical node could have subscribed to the topic in question.

## Nodes and Ports

An MQTT-LCP network consists of physical computers connected to the TCP communications bus (WI-FI or wired Ethernet). One of these computers runs the MQTT broker software. The other computer run applications that do messaging with the broker and interface to model railroad hardware (signals, buttons, switch motors, etc).  These applications may be running singly on a small computer like a ESP32 or PI Zero or may be multitasking with other application on larger computers like s PI4.

In the context of MQTT-LCP, the term "NODE" refers to an instance of an application running on a computer connected to the TCP bus. One computer may host multiple "NODES".

A single "NODE" may be configured to manipulate several pieces of hardware: switch machines, signals, locos.

For example, let assume a given node represents a tower.  In my area there was a tower called "harris". So, I will configure this node to identify itself on the network as "harris".  If I connect 8 servo switch machines via I2C to the computer running "harris" and I configure "harris" to manipulate these servos.  "harris" is the node. 1-8 are the ports.  Message topics might look like this:

* "cmd/switch/harris/1/req"
* "cmd/switch/harris/2/req"   

## Message Topics

The MQTT message topics used in MQTT-LCP follow a simple, multi-level pattern suggested by [Amazon AWS MQTT whitepaper.](https://d1.awsstatic.com/whitepapers/Designing_MQTT_Topics_for_AWS_IoT_Core.pdf)

"msg-type/trains/topic-type/node/port/cmd-type"

* msg-type: MQTT-LCP follows the pattern recommended in the AWS:
  - "cmd": a message requesting an action or a response to a request for an action. (see command type)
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
* node: The mqtt client name.
* port: The device port on the node being referenced
* cmd-type: only used on "cmd" type messages.  Indicates type of command:
  - "req": request for an action to be taken. "throw a turnout"
  - "res": response to an action request. "turnout thrown" or "Opps, could not throw turnout"
  
## Message Body

Message topics are used to control the routing of the messages.  They are similar to the address on a snail-mail envelop on the "to:" on an email.  The MQTT message body contains the contents, body of the message.

MQTT-LCP uses a JSON formatted message body.  Each message body's JSON conforms to a format suggested by the [Amazon AWS Whitepaper.](https://d1.awsstatic.com/whitepapers/Designing_MQTT_Topics_for_AWS_IoT_Core.pdf) 

Some sample message bodies:


