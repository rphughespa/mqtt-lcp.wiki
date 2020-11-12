# MQTT-LCP Deployment

## MQTT Computers

There are many different type of computers used in a MQTT deployment.  This example is primary based on Raspberry PI 4 computers.  Using a single primary device simplifies management of the layout.  

Why RPI4?  

* It is cheap 
* It is relatively powerful.  It can run several applications at the same time.
* Extremely well supported both in the software it can run but also in accessory hardware available
* Supports 1GB wired Ethernet
* Supports multiple I2C buses
* Supports several USB connections


The MQTT LCP deployment described here consists of 6 different uses of PI4's:

* MQTT LCP Throttle : A PI4 with a PI 7" touch screen.
* * MQTT THrottle -  A throttle application node that communicates to the DCC command station using MQTT LCP messaging.
 
* MQTT LCP Broker : A PI4 running two different software applications:
* * Mosquitto - An freeware MQTT broker.
* * MQTT Regsitry - A central data storage/distribution application node.  Persists data and distributes data to other nodes. Alos responsible for node discovery.

* MQTT  LCP Command Station : A PI4 that provides command station functionality
* * Mqtt DCC Command - An application node that receives throttle commands via MQTT LCP messaging.  The node translates those commands into one needed by two different backends that drive DCC out to the track:
* * * DCC++ Backend - Interfaces via USB to an Arduino running DCC++ software.
* * * WiThrottle Backend - Makes WiThrottle client connection to a WiThrottle server that in turn drives DCC out to the track.  One client connection is made to the WiThrottle server for each throttle connection made to the MQT DCC Command node.  

* MQTT LCP Tower : Controls various track side devices.  A layout will generally have mode than one tower computer in its deployment.
* * MQTT Servo - Application node that controls I2C connected servers for turnouts
* * MQTT Switch - Application node that controls switch motors via 5v IO logic connected to an I2C interface.
* * MQTT Sensor - Application node that responds to various 5v IO sensors connected to an I2C interface.
* * MQTT Signal - Application node that control signal light via 5v IO logic connected to an I2C interface.
* * MQTT Railcom - Application node that responds to Railcom messages received via USB interface.
* * MQTT RFID - Application node that responds to RFID messages received via I2C interface.
* * MQTT Dispatcher - Application that supports train movement control via warrants.

* MQTT LCP Bridge - Bridges MQTT LCP to other model railroad protocols
* * MQTT LCC Bridge - Converts simple LCC switch and sensor messages to/from MQTT LCP 
* * MQTT Loconet Bridge - Converts simple Loconet switch and sensor messages to/from MQTT LCP 
* * MQTT Withrottle Server - Allows WiThrottle clients throttles to connect and converts WiThrottle messages to/from MQTT LCP messages.

Notes:

1. Although the tower computer can run many different application nodes at the same time, in the real world there is a limitation on how many devices can actually be connected to a RPI4 at the same time.  Out of the box, the RPI4s support a single I2C bus. Other buses can be established using GPIO pins.  To keep some sanity, only one application node should "own" any single I2C bus at a time. Therefore, depending on individual needs, the logic from multiple nodes may have to be combined into fewer, multiple purpose nodes.  For example, a common tool used for adding 5vIO logic to a RPI4 is a device call a port expander.  A popular device is the MCP23017 which has 16 IO ports.  It is easy to host 4-8 of these on a single RPI4 I2C bus. Thus yielding 64-128 IO ports.  With that many ports available on one bus, combining the application nodes that use 5v IO logic into a single application might make sense.

2. In addition to the application nodes listed above, each computer also runs a Supervisor application node. This node just subscribes to "shutdown" and "reboot" MQTT-LCP messages.  When either is received, the Supervisor node does a clean shutdown or reboot of the computer it is hosted on.  This allows for a single MQTT-LCP broadcast message to force a clean shutdown of the entire layout at the same time.



