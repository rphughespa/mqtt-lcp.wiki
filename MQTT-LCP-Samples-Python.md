# MQTT LCP Sample Applications Python
## Python Platform

The Python based applications are all rather similar.  
* They all import a great deal of code from the Python libraries and the local "/lib" folder. 
* The code has been tested with Python version 3.9. 
* The code runs on the Raspbian Operation system, Bullseye release.
* The applications are multi-processed.  Each type of IO (MQTT, I2C, etc) runs on a separate processes.
* Although targeted to Raspberry PI they have been run on Ubuntu 22.04 based computers.
* For the most part, the apps provide an interface between MQTT-LCP messaging and hardware devices.
* There are three types of connections supported:
  *  TCP Sockets (well, not really hardware): Used  for WiThrottle communications.
  *  USB - Used to connect to a DCC++ Arduino based command station and other devices with an USB interface.
  *  I2C - This serial bus is used to connect to many different sensor and switch devices.
* A node application only uses one of these interfaces. K.I.S.S. I.e. a node app is either an I2C app or a USB app.
* Although a single app uses one interface, several node apps can run on the same computer. Just ensure there is no conflict over the needed interfaces.


