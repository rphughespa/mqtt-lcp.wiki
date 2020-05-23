# MQTT Overview

MQTT is a publish subscribe messaging protocol.  The design consists of a cental message broker and one or more client nodes. Messages send and received consist of a topic and a body.  The topic classifies the type of the message being send.  The body is the message payload information being passed from sender to receiver.

When a node wants to receive messages it connects to the broker as a client.  The receiver then "subscribes" to certain message topics that it is interested in.  When a message passes through the broker that matches the topic specified, that message is passed to all client nodes that have subscribed to it.  Both the message topic and body are passed to the subscribing client node.

To send a message, a client node must connect to the broker and "publish" a message.  The message has a topic and a body.

Client can both subscribe to messages and also publish them.

Message transactions can be one to one to none, one or one to many.  It simple depends on how may client nodes have subscribed to a particular message topic.  The publishing client node does not know who has subscribed to a topic or how many have subscribed. 

Message bodies are not processed by the MQTT broker, they are just passed through.  As far as the MQTT broker is concerned, message bodies are just a bags of bytes.

However, in MQTT-LCP the message bodies are all JSON formatted text.

On the other hand, the format of the message headers is important to MQTT.  The headers are simple strings containing text values separated by slashes.  Thinks of the topic as a file path name on a computer operating system.  For example, a file path in Linux might be "/home/myname/downloads/newfile".  MQTT topics follow a 
similar pattern: "toplevel/lowerlevel/evenlowerlevel/bottomlevel". Note: the leading "/" is not present.

In addition of explicitly specifying every level of you topic, MQTT allows for the use of two wildcards. 

* "#" : multiple level wildcard: match anything at this level and below:<br/>
        "toplevel/lowerlevel/#" will match:<br />
            "toplevel/lowerlevel/evenlowerlevel" and<br /> 
            "toplevel/lowerlevel/evenlowerlevel/bottomlevel"<br />

* "+" : single level wildcard: match anything at this level:<br />
        "toplevel/+/evenlowerlevel/bottomlevel" will match:<br /> 
            "toplevel/lowerlevel/evenlowerlevel/bottonlevel" and<br /> 
            "toplevel/lowerlevel2/evenlowerlevel/bottomlevel"<br />
                but not:<br />
            "toplevel/lowerlevel/evenlower2/bottonlevel"<br />

For more information about MQTT, please check out the numerous MQTT web sites available
