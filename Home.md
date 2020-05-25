# Welcome to the mqtt-lcp wiki!

# MQTT Layout Control Protocol
## Applying MQTT to model railroad layout control.

This repository contains information and code that can be used to control various parts of a model railroad layout using MQTT messaging. It is proposed that off-the-shelf small single board computers (SBC) and micro-controllers be used as communication nodes on a layout. These various computers provide the communication "plumbing" between various existing model railroad hardware devices.

The MQTT-LCP protocol covers most, if not all, aspects of operating a model railroad using computers: controlling locos, operating turnouts and turntables, setting signals, and reading sensors. MQTT-LCP is arguably one of the most complete model railroad bus protocols.

The nodes communicate via TCP (either WI-FI or wired Ethernet) using the MQTT messaging protocol. On the hadware interface side of the nodes, they interact with other hardware via I2C serial bus or USB serial bus. A some nodes will be specialized to interface with existing model railroad buses.  These nodes will "bridge" between MQTT-LCP and other protocols.  "Bridges" for DCC++, WiThrottle, LocoNet, and LCC are planned. With the exception of WiThrottle, the bridges will interface via USB connection to the other bus interface devices. 

The messaging protocol described here is a based on an [Amazon AWS MQTT whitepaper](https://d1.awsstatic.com/whitepapers/Designing_MQTT_Topics_for_AWS_IoT_Core.pdf).

Those familiar with existing model railroad bus protocols like LocoNet or LCC may find the messaging formats described here to be a wee bit verbose.  Well, truth be told, the MQTT message bodies in MQTT-LCP are huge compared to other, older, protocols.  

However, before you dismiss this protocol because of the message body sizes please keep in mind a few important factors:

* In MQTT messaging, node application programs only receive and need to process those few messages directed to them. They do process all messages on the bus. Even small ESP32 microcontrollers running micropython perform well.  This is in contrast to LocoNet and LCC nodes that are daisy-chained together on their buses and see all messages. These nodes must parse all the messages to find the few they should act on.

* MQTT operates on Internet speed TCP buses.  The hardware level bus is either WI-FI or wired Ethernet.  The slowest WI-FI speeds are about 3000 times faster than the LocoNet bus speed and about 400 times faster than the LCC Can bus speed.  For 1GBit wired Ethernet, the differences are 60,000 faster than LocoNet and 7000 times faster than LCC.

* The "verbose" nature of the message bodies allow the protocol to easily encompass all facets of model railroad operations.  Model railroad use case can easily be modeled with MQTT and JSON message bodies.  

* Since MQTT and JSON are widely supported in the Internet Of Things(IOT), many choices of off-the-shelf hardware and software are available for implementation of MQTT-LCP. We only need custom hardware to operate our individual layout devices (signals, turnout motors, etc), not for communication.
