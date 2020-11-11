# MQTT-LCP Deployment

## MQTT Computers

There are several different type of computers used in this MQTT LCP deployment.  The bulk of the computers involved are Raspberry PI 4 computers.  Using a single primary device simplifies management of the layout.  

Why PI4?  
* It is cheap 
* It is relatively powerful.  It can run several applications at the same time.
* Extremely well supported both in the software it can run but also in accessory hardware available
* Supports 1GB wired Ethernet
* Supports multiple i2c buses
* Supports several USB connections


The MQTT LCP deployment described here consists of 6 different uses of PI4's:

* MQTT LCP Throttle : A PI4 with a PI 7" touch screen running a throttle application node that communicates to the DCC command station using MQTT LCP messaging.
 
* MQTT LCP Broker : A PI4 running two different software applications:
* * Mosquitto - An freeware MQTT broker.
* * MQTT Regsitry - A central data storage/distribution application node.  Persists data and distributes data to other nodes.

* MQTT  LCP Command Station : A PI4 that provides Command Station functionality
* * Mqtt DCC Command - An application node that receives throttle commands via MQTT LCP messaging.  The node translates those commands into one needed by two different backends that drive DCC out to the track:
* * * DCC++ Backend - Interface via USB to an Arduino running DCC++ software.
* * * WiThrottle Backend - Makes WiThrottle client connection to a WiThrottle server that in trun drives DCC out to the track.  One client connection is made to the WiThrottle server for each throttle connection made to the MQT DCC Command node.  

* MQTT LCP Tower : Controls various track side devices.  A layout will generally have mode than one Tower computer in its deployment.
* * MQTT Servo - Application node that controls I2C connected servers for turnouts
* * MQTT Switch - Application node that controls switch motors via 5v IO logic.
* * MQTT Sensor - Application node that responds to various 5v IO sensors.
* * MQTT Signal - Application node that control signal light via 5v IO logic.
* * MQTT Railcom - Application node that responds to Railcom messages received via USB interface.
* * MQTT Dispatcher - Application that supports train movement control via warrants.

* MQTT LCP Bridge - Bridges MQTT LCP to other model railroad protocols
* * MQTT LCC Bridge - Converts simple LCC switch and sensor messages to/from MQTT LCP 
* * MQTT Loconet Bridge - Converts simple Loconet switch and sensor messages to/from MQTT LCP 
* * MQTT Withrottle Server - Allows WiThrottle clients WIFI throttles to connect and converts WiTHrottle messages to/from MQTT LCP messages.


