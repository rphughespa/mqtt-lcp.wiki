# Welcome to the mqtt-lcp wiki!

# MQTT Layout Control Protocol
## Applying MQTT to model railroad layout control.

This repository contains information and code that can be used to control various parts of a model railroad layout using MQTT messaging. It is proposed that off-the-shelf small single board computers (SBC) and micro-controllers be used as communication nodes on a layout. These various computers provide the communication "plumbing" between various existing model railroad hardware devices.


[[https://github.com/rphughespa/mqtt-lcp/blob/master/images/mqtt-lcp-deployment.png|alt=mqtt-lcp-deployment]]

The MQTT-LCP protocol covers most, if not all, aspects of operating a model railroad using computers: controlling locos, operating turnouts and turntables, setting signals, and reading sensors. MQTT-LCP is arguably a very complete model railroad bus protocol.

The implementation consist of various software nodes deployed on a few computer devices.  The devices communicate via TCP (either WI-FI or wired Ethernet) using the MQTT messaging protocol. On the hardware interface side of the nodes, most will interact with other model railroad hardware via the I2C serial bus or the USB serial bus. 

Some nodes will be specialized to interface with existing model railroad buses.  These nodes will "bridge" between the MQTT-LCP protocol and other protocols.  "Bridges" for WiThrottle, LocoNet, and LCC are planned. With the exception of WiThrottle, the bridges will connect via USB connections to interface devices on the the other buses. 

The messaging protocol described here is a based on an [Amazon AWS MQTT whitepaper](https://d1.awsstatic.com/whitepapers/Designing_MQTT_Topics_for_AWS_IoT_Core.pdf).

Those familiar with existing model railroad bus protocols like LocoNet or LCC may find the messaging formats described here to be a wee bit verbose.  Well, truth be told, the MQTT message bodies in MQTT-LCP are huge compared to other, older, protocols.  

However, before you dismiss this protocol because of the message body sizes please keep in mind a few important factors:

* In MQTT messaging, node application programs only receive and need to process those few messages directed to them. They do not process all messages on the bus. Even small ESP32 microcontrollers running micropython perform well. 

* MQTT operates on Internet speed TCP buses.  The hardware level bus is either WI-FI or wired Ethernet.  The slowest WI-FI speeds are about 3000 times faster than the LocoNet bus speed and about 400 times faster than the LCC Can bus speed.  For 1GBit wired Ethernet, the differences are 60,000 faster than LocoNet and 7000 times faster than LCC.

* The "verbose" nature of the message bodies allows the protocol to easily encompass all facets of model railroad operations.  Model railroad use cases can easily be modeled with MQTT topics and JSON message bodies.  

* Since MQTT and JSON are widely supported in the Internet Of Things(IOT), many choices of off-the-shelf hardware and software are available for implementation of MQTT-LCP. We only need custom hardware to operate our individual layout devices (signals, turnout motors, etc), not for communication.
