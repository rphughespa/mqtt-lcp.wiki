# MQTT Overview

MQTT-LCP is a specialization of the industry standard MQTT protocol. 

MQTT is a publish-subscribe messaging protocol.  The design consists of a central message "broker" and one or more "client" nodes. 

Messages that are sent and received consist of a topic and a body.  The topic classifies the type of the message being send. The body is the message information payload being passed from sender to receiver.

When a node wishes to receive messages it connects to the broker as a client.  The receiver then "subscribes" to certain message topics that it is interested in.  When a message passes through the broker that matches the topic specified, that message is passed to all client nodes that have subscribed to it.  Both the message topic and body are passed to the subscribing client node.

To send a message, a client node connects to the broker and "publishes" a message.  The message has a topic and a body.

Client nodes can both subscribe to messages and also publish them.

Message transactions can be one-to-none, one-to-one, or one-to-many.  It simply depends on how may client nodes have subscribed to a particular message topic.  The publishing client node does not know who has subscribed to a topic or how many have subscribed. 

Message bodies are not processed by the MQTT broker, they are just passed through.  As far as the MQTT broker is concerned, message bodies are just a bags of bytes.

> Note: In MQTT-LCP the message bodies are all JSON formatted text.

The format of the message topics is important to MQTT.  Topics drive the deliver system. The message topics are simple strings containing text values separated by slashes.  Think of the message topic as similar to a file path name on a computer operating system.  

For example, a file path in Linux might be:<br />"/home/myname/downloads/newfile".  

MQTT topics follow a similar pattern:<br />”toplevel/lowerlevel/evenlowerlevel/bottomlevel". 

> Note: the leading "/" is not present.

> It is a best practice to limit clients name and topic values to lowercase a-z, 0-9 and hyphen.<br />
    "cmd/trains/sensor/tower-01/steel-mill-siding"<br />
not<br />
    "Cmd/Trains/Sensor/Tower:01/steel_mill_siding"

In addition to explicitly specifying every level of your topics, MQTT allows for the use of two wildcards. 

* "#" : multiple level wildcard: match anything at this level and below:<br/>
        "toplevel/lowerlevel/#" will match:<br />
            "toplevel/lowerlevel/evenlowerlevel"<br />
               and<br /> 
            "toplevel/lowerlevel/evenlowerlevel/bottomlevel"<br />

* "+" : single level wildcard: match anything at this single level:<br />
        "toplevel/+/evenlowerlevel/bottomlevel" will match:<br /> 
            "toplevel/lowerlevel/evenlowerlevel/bottonlevel"<br />
               and<br /> 
            "toplevel/lowerlevel2/evenlowerlevel/bottomlevel"<br />
                but not:<br />
            "toplevel/lowerlevel/evenlower2/bottonlevel"<br />

For more information about MQTT, please check out the numerous MQTT web sites available
