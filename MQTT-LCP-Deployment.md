# MQTT-LCP Deployment

## MQTT Computers

There are several different type of computers used in this MQTT LCP deployment.  The bulk of the computers involved are Raspberry PI 4 computers.  Using a single primary device simplifies management of the layout.  

Why PI4?  
* It is cheap 
* Extremely well supported both in the software it can run but also in accessory hardware available
* Supports 1GB wired Ethernet
* Supports multiple i2c buses
* Supports several USB connections


The MQTT LCP deployment described here is made up of 6 different type of PI4's:

* MQTT Throttle : A PI4 with a PI 7" touch screen running an throttle application node that communicates to the DCC command station using MQTT LCP messaging.  
* MQTT LCP Broker : A PI4 running two different software applications:
* * Mosquitto : An freeware MQTT broker.
* * Mqtt DCC Command : An application node that received it comand svia MQTT LCP messaging.  The node translated those commands into one of two different backends that drive DCC out to the track:
* * * DCC++ Backend : Interface via USB to an Arduino running DCC++ software.
* * * WiThrottle Backend : Makes WiThrottle client connection to a WiThrottle server that drives the DCC out to the track.  One client connection is made to the WiThrottle server for each throttle connection made to the MQQT DCC Command node.   

