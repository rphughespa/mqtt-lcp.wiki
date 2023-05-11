# MQTT-LCP Messages

## Message Types

There are two basic types of messages in MQTT-LCP: "command" and "data".

### Data messages

The "data" type messages are used to report information from one node to other nodes on the layout the concerning the state of "something". The data messages are intended to be one-to-many.  

The "something" could be a signal: "signal block-1 is now set to approach".  Or it could be a turnout: "turnout steel-mill has been closed". Or it could be a loco: "loco 123 has been released by throttle one".

The "something" could also be a "ping" message proclaiming that the node is alive and running well. Or a "fastclock" message that nodes can consume to synchronize times across the layout.

Data type message topics always begin with the prefix "dt":
* "dt/mqtt-lcp/`<type>`/`<node-id>`/`<port_id`" - data message

## Command messages

The other broad class of messages are "commands".  These messages are intended to be one-to-one type messages. One node requests another node perform an operation. "Set signal block-1 to approach".  The subscribing node processes the command request and publishes a response. "Signal 123 has been set to approach". 

> Since MQTT topics are being used to control message flow, the requesting node does not really know which actual node will respond to the command request. Any physical node could have subscribed to the topic in question.

Command message topics begin with the prefix of "cmd". Whether a "command" message is a request or response is indicated by the last term of the topic: 
* "cmd/mqtt-lcp/`<type>`/`<node-id>`/`<port-id>`/req" - command request
* "cmd/mqtt-lcp/`<type>`/`<node-id>`/`<port-id>`/res" - command response

> Response? Why do nodes need to send a response?<br />Please remember that MQTT is a distributed message system. The node making a request does not directly communicate with the node that will perform the operation.  All messaging is indirect via a broker computer.  Without a response mechanism, the requestor does not know if its request was even received let alone successfully carried out. 

> MQTT does have a built in mechanism to ensure messages are delivered.  It is callEd Quality if Service (QOS).  It is a mechanism handled in the low level MQTT client library code.  Depending which client library you are using you may see different levels of support for QOS.  The lowest level of QOS, level 0 is fine to use for MQTT-LCP.

### Session ID

Two particular parts of the request body are very import in the request/response pair.  First, the request body must contain a session id that requestor uses to match responses to outstanding request.  A requestor may have many outstanding requests at one time.  Imaging a throttle requesting a certain route. If there are six turnouts in the route, the throttle may issue six different switch requests.  Having the same session id in the response that was in the request allows the throttle to know which switches were changed by matching responses to requests.

### Respond To

The other important part of the request is the "respond-to".  It is used by the responder as the topic of the response it publishes to the requestor.  In snail-mail terms, it is the return address or in email it is the “from”. 

It is recommended that the response topic be the in this form:

Topic: `cmd/mqtt-lcp/node/node-id'<br />

To receive the responses, the requesting node would subscribe to:

Subscribe: `cmd/mqtt-lcp/node/node-id`<br>

Thereafter no matter what kind of request (track, cab,switch) was made by the requestor node, the responses could be received at one point in app. 

### Example topics

> In the examples a common set of names are used:<br />
> * bayside - a section of the layout called "bayside"<br />
> * bayside-tower - a computer running node application that deal with devices in the "bayside" section of the layout<br />
> * bayside-switches - a node application controlling switches in "bayside"<br />
> * bayside-sensors - a node application reporting data from sensors in "bayside"<br />
> * desktop-throttle - a node application that represents a physical throttle<br />

Some common topic subscriptions:

* cmd/mqtt-lcp/node/bayside-switches/* - subscribe to all messages directed to node "bayside-switches"
* cmd/mqtt-lcp/node/all/* - subscribes to messages directed in general to all nodes ("shutdown", etc)
* cmd/mqtt-lcp/switch/bayside-switches/+ - subscribe to all switch messages for "bayside-switches".
* dt/mqtt-lcp/sensor/* - subscribe to all sensor messages
* dt/mqtt-lcp/registry/+/fastclock - subscribe to fastclock messages

## A Rose by any other name...

Neither MQTT nor MQTT-LCP prescribe any single naming convention.  Both allow great flexibility in assigning names.  Although lower case "a-z", "0-9" and "-" is the recommended character set for names, how you use them is up to you.  For example you could use "m101" to identify a switch, or "steel-mill-siding" or "switch-101", or "bayside/steel-mill-siding", etc. 

If your devices participate in club or meet-up events, you might may to adopt a simple prefix for your names.  Instead of "m101" or "bayside/steel-mill-siding" you might prepend you initials or other code: "abc-m101" or "abc-bayside/steel-mill-sidign".

A difficulty in assigning names arises is when we use hardware contentrator in our layouts.  Assume that in a theoretical world we would have a single addressable compute device per hardware gizmo we deploy.  For each switch would have its own addressable intelligence. In terms of MQTT that might translate to an individual computer, say an esp32, attached to each switch motor.  This arrangement might work but in the real world it would be a bit expensive and might have network issues with dozens of WIFI devices networked on your layout.

Most of us use some sort of device control concentrator.  A stall motor controller that interfaces to 4 stall motors.  A server controller that controls 8 servos.  An Railcom reader that has 16 block detectors.  A single compute device may interface to one or more of these concentrator. MQTT messages need to get to the correct concentrator to tell it which of its connected devices to manipulate. 

To express this multiple levels of addressing, MQTT-LCP uses the terms "node" and "port".  

## Nodes

An MQTT-LCP network consists of physical computers connected to the TCP communications bus (WI-FI or wired Ethernet). One of these computers runs the MQTT broker software. The other computers run applications that do messaging with the broker and interface to model railroad hardware (signals, buttons, switch motors, etc).  These applications may be running singly on a small computer like a ESP32 or Raspberry PI Zero or may be multi-tasked with other applications on larger computers like a Raspberry PI 4 (or clones).

In the context of MQTT-LCP, the term "NODE" refers to an instance of an application running on a computer connected to the TCP bus. One computer may host multiple "NODES". Each "NODE" would have its own client connection to the MQTT broker.

> Your MQTT client must have a unique name among all client nodes connecting to your broker. A best practice is to limit the client name to 20 characters consisting of lowercase a-z, 0-9, and hyphen. The MQTT client names does not have to match the logical node name you use in NQTT-LCP but it is recommended to make them the same.  For example, application node "bayside-switches" is registered with MQTT as client "bayside-switches".

> To confuse matters, the computer that your MQTT-LCP apps runs on also should have a unique host name withing your local network.  Most operating systems will publish this name to other computers using a local mDNS protocol.  This allows your computers to be referenced via a ".local" type of name reference,eg "bayside-tower.local".  This eliminates having to deal with IP addresses when accessing the computer. It is probably a good idea to use a different host name for the computer versus the mqtt client names used by the applications as you may be running multiple applications on one computer. Eg "bayside" may be hosting both "bayside-switches" and "bayside-sensors". 

A single "NODE" may be configured to manipulate several pieces of hardware: switch machines, signals, locos.

Lets assume a given node represents a prototype tower.  In our example layout there is an area called "bayside".  So you might call the computer controlling devices in this are of the layout as "bayside-tower".  Lets also assume that there are a set of switches controlled by a node application running on "bayside-tower" computer.  We can give this application the node name (mqtt client id) of "bayside-switches".  If we also control signals from the "bayside-tower" computer, we might give that application node the node name of "bayside-signals".

Command message topics might look like this:

* "cmd/mqtt-lcp/node/bayside-switches/steel-mill-siding/req"
* "cmd/mqtt-lcp/node/bayside-signals/eb-main/req"   

Depending on the layout and the devices deployed you might have a instance where one piece of hardware controls devices in several sections of the layout.  Lets assume there are three sections in the layout, "bayside", "city", "rural".  It is possible that there might be a single servo concentrator that controls turnout servos in all three sections.  How can we address these turnout servo in the context of their sections?  How do we throw the turnout at the "steel mill" siding in "bayside" using "bayside/steel-siding" and close the turnout at "track 1" at the "station" in the "city" using "city/station-track-1" if both servos are connected to the same computer?

The answer lies the magic of MQTT topics.  A application node must connect to MQTT using a unique client name.  But, that client node can subscribe to any number of topics.  If our example, lets call our program, application node, "mqtt-servos".  Then we have that node subscribe to:

* cmd/mqtt-lcp/node/mqtt-servos/# - messages sent to the application node itself
* cmd/mqtt-lcp/switches/bayside/# - messages sent to "bayside" switches
* cmd/mqtt-lcp/switches/city/# - messages sent to "city" switches
* cmd/mqtt-lcp/switches/rural/# - messages sent to "rural" switches

The MQTT topics make it easy to adapt a logical view of the layout devices into the actual hardware needed to manipulate them.


## Ports

Ports are logical representations of physical devices controlled by a application node.  An example would be a servo controlling a turnout.  A command request message published to the "bayside-switches" node might have a port specification of "steel-mill-siding" that represents the siding turnout to the "steel mill" siding in the "bayside" section of the layout. 

The application node "bayside-switches" would do the translation between port "steel-mill-siding" to whatever is needed address the controlling hardware device. For example, "steel-mill-siding" might translate into "set pin 7 high on the "a" block of the port expander at address 0x78 on i2c bus 1".  

All of theses details are hidden from the node that published the request to move the turnout.  All the requester needs to know is "bayside-switches/steel-mill-siding".  



## Message Topics

The message topics used in MQTT-LCP follow a simple, multi-level pattern suggested by [Amazon AWS MQTT whitepaper.](https://d1.awsstatic.com/whitepapers/Designing_MQTT_Topics_for_AWS_IoT_Core.pdf)

msg-type/**mqtt-lcp**/topic-type/node-id/port-id/cmd-type


* msg-type: MQTT-LCP follows the pattern recommended in the AWS:
  - "cmd": a message requesting an action or a response to a request for an action. (see command type)
  - "dt": a message containing data that may be of interest to other MQTT-LCP nodes
* "**trains**" : All MQTT-LCP topics have "trains" as their second level topic.
* topic_type: The type of message:
  - "registry - registry message
  - "fastclock" - fastclock message
  - "ping" - a "heartbeat" type message published by all MQTT-LCP nodes periodically (every few seconds)
  - "sensor" - a message published containing data from a sensor
  - "cab" - a message published to control a loco direction/speed/functions
  - “signal” - a message to set a signal to specific aspect 
  - "switch" - a message to control a binary device (on/off, throw/close, etc) like a turnout or a light bulb
  - "node" - a message to a specific MQTT-LCP node application or "all" if message is for all nodes.
> It is recommended that all nodes subscribe to "cmd/trains/node/all/req" and "cmd/trains/node/node-name/#" where "node-name" is the name of the node.

* node-id: The name of the application node.

> The "node-id" segment of the topic changes meaning depending on the message type.  The "node-id" segment in the topic for command request and data message is always the node involved in the action.  On the other hand, the "node-id" segment in the topic of a command response is the node that requested the action.

* port-id: Optional identifier for a port controlled by a node.
  -  dt/trains/sensor/bayside-sensors/steel-mill - a "sensor" data message about the "steel-mill" port on the "bayside-sensors" node.
* cmd-type: only used on "cmd" type messages.  Indicates type of command:
  - "req": request for an action to be taken. "throw a turnout"
  - "res": response to an action request. "turnout was thrown" or "Error, could not throw turnout"
  
> Why "switch" and not "turnout"?<br />Many model railroad bus system use the term "turnout" to represent the motor that changes the state of a track turnout. The associated commands are often "throw" and "close".  This metaphor is twisted a bit to control other devices like lights or animation controlled by stationary DCC decoders.  So instead of turning a light "on/off", they use the turnout commands "throw/close".<br />
MQTT-LCP take a more generic case of "switch" representing anything that has a binary state.  "Open/close", "throw/close", "on/off", "activate/deactivate", and "1/0" can be all used within a switch request/response. Turnouts commands can be "throw" and "close" while light bulbs can be "on" and "off".  Whatever makes sense in a particular context.       


## Message Body

MQTT message topics are used to control the routing of the messages.  They are similar to the address on a snail-mail envelop or the "to:" on an email.  

The MQTT message body, on the other hand, contains the contents of the message.

MQTT-LCP uses a JSON formatted message body.  Each message body's JSON conforms to a format suggested by the [Amazon AWS Whitepaper.](https://d1.awsstatic.com/whitepapers/Designing_MQTT_Topics_for_AWS_IoT_Core.pdf) 

There are some common elements in all the MQTT-LCP JSON message bodies:

* root-element : Type of message ("sensor", "ping", "switch", etc), matches topic type in the message topic.
* "version" : version number of MQTT-LCP JSON format
* "timestamp" : time message was sent in seconds since the unix epoch (real time, not fastclock)
* "session-id" : a unique identifier for the message. 
> Exception: The session-id in a response must match the session-id of the corresponding request message.
* "node-id" : The application node id to receive the message. Matches node-id in message topics.
* "port-id" : The port on the receiving node to which the message is to be applied.  Matches port-id in the message topic
* "identity" : Optional. The identification of a specific item like a loco or rfid tag.
* "respond-to" " Message topic to be used in the response to a command request.  The "return address".
* "publisher": Node ID of the publisher of the message.
* "state" : The state being requested to be changed or the current state being reported.
* * State has two sub elements:
* * * desired : The state to which the port is to be changed: "close", "off", etc. Used in command type messages
* * * reported : The current state of a port: "closed", "off", etc.  Used command response and data messages
* "metadata" : Optional. Varies by message type.

Each message type is documented separately. 

Here are some example MQTT-LCP message bodies with their associates message topics:<br />

Topic: `dt/mqtt-lcp/tower/mqtt-registry/fastclock`<br />
Body: `{"tower": {"version": "1.0", "timestamp": 1590338228, "session-id": "dt1590338228",`<br /> 
`"node-id:": "mqtt-registry",`<br />
`"port-id:": "fastclock", `<br />
`"state": {"reported": "run"},`<br /> 
`"metadata": {"fastclock": {`<br />
`"current": {"epoch": 1605207418, "datetime": "2020-11-12T13:56:58"},`<br /> 
`"fastclock":{"epoch": 1605213628, "datetime": "2020-11-12T15:40:28"},`<br />
`"ratio": 4}}}}
`<br />

Topic: `dt/mqtt-lcp/ping/mqtt-registry`<br />
Body: `{"ping":{"node-id":"mqtt-registry","timestamp":1605207768,"version":"1.0"},`<br />
`"node-id:": "mqtt-registry",`<br />
`"state":{"reported":"ping"}}`<br />

Topic: `dt/mqtt-lcp/sensor/bayside-sensors/steel-mill-siding`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121",`<br />
`"node-id": "bayside-sensors", "port-id": "steel-mill-siding","identity":"123498764567"`<br /> 
`"state": {"reported": "detected"},`<br /> 
`"metadata": {"type": "rfid"}}}
`<br />

Topic: `dt/mqtt-lcp/sensor/bayside-sensors/block-1`<br />
Body: `{"sensor": {"version": "1.0", "timestamp": 1590339121, "session-id": "dt:1590339121",`<br /> 
`"node-id": "bayside-sensors", "port-id": "block-1", "identity":"1234",`<br />
`"state": {"reported": "entered"},`<br />
`"metadata": {"type": "railcom", "facing":"nornal"}}}
`<br />

Topic: `cmd/mqtt-lcp/switch/bayside-switches/siding-north-east/req`<br />
Body:`{"switch": {"version": "1.0", "timestamp": 1577804139, "session-id": "req:1577804139",`<br /> 
`"respond-to": "cmd/trains/node/desktop-throttle/res",`<br /> 
`"node-id": "bayside-switches", "port-id": "siding-north-east",`<br /> 
`"state": {"desired": "close"}}}`<br />

Topic: `cmd/mqtt-lcp/node/all/req`<br />
Body: `{"node": {"version": "1.0", "timestamp": 1590344126, "session-id": "req:1577804139",`<br />
`"respond-to": "cmd/trains/node/desktop-throttle/res",`<br /> 
`"node-id": "all",`<br /> 
`"state": {"desired": "shutdown"}}}`<br />

Topic: `dt/mqtt-lcp/signal/bayside-signals/block-1`<br />
Body: `{"signal": {"version": "1.0", "timestamp": 1590344126, "session-id": "dt:1590344126",`<br />
`"node-id": "bayside-signals", "port-id": "block-1",`<br /> 
`"state": {"reported": "approach"}}}`<br />



