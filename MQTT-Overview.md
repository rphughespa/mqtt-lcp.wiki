# MQTT Overview

MQTT is a publish subscribe messaging protocol.  The design consists of a cental message broker and one or more client nodes. Messages send and received consist of a topic and a body.  The topic classifies the type of the message being send.  The body is the message payload information being passed from sender to receiver.

When a node wants to receiver messages it connects to the brokers as a client.  The receiver then "subscribes" to certain message topics that it is interested in.  When a message passes through the broker that matches the topic specified, that message is pass to all client nodes that have subcribed to it.  Both the message topic and body are passed to the receiver client node.

To send a message, a client node must connect to the broker and "publish" a message.  The message has a topic and a body.

Message bodies are not processed by the MQTT broker, they are just passed through.  As far as the broker is concerned they are just a bag of bytes.

However, in MQTT-LCP the message bodies are all JSON formated text.

