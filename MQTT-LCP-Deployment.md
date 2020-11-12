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

[[https://github.com/rphughespa/mqtt-lcp/blob/master/images/mqtt-lcp-deployment.png|alt=mqtt-lcp-deployment]]

The MQTT LCP deployment described here consists of 6 different uses of PI4's:

* [MQTT LCP Bridge - Bridges MQTT LCP to other model railroad protocols.](MQTT-LCP-BRIDGE)
* [MQTT LCP Broker : A PI4 running two different software applications.](MQTT-LCP-BROKER)
* [MQTT  LCP Command Station : A PI4 that provides command station functionality.](MQTT-LCP-COMMAND-STATION)
* [MQTT LCP Tower : Controls various track side devices.](MQTT-LCP-TOWER)
* * It is assumed that any given layout will deploy multiple MQTT-LCP Tower computers
* [MQTT LCP Throttle : A PI4 with a PI 7" touch screen.](MQTT-LCP-THROTTLE)

Notes:

In addition to the application nodes listed above, each computer also runs a Supervisor application node. This node just subscribes to "shutdown" and "reboot" MQTT-LCP messages.  When either is received, the Supervisor node does a clean shutdown or reboot of the computer it is hosted on.  This allows for a single MQTT-LCP broadcast message to force a clean shutdown of the entire layout at the same time.



