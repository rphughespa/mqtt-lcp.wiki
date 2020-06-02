# MQTT LCP Sample Applications: Python
## Python Platform

The Python based applications are all rather similar.  
* They all import a great deal of code from the Python libraries and the local "/lib" folder. 
* The code has been tested with Python version 3.7. 
* The code runs on the Raspbian Operation system, Buster release.
* The applicarion are multithreaded.  Each type of IO (MQTT, I2C, etc) runs on separate threads.
* The main class is a derived from a stack of derived classes. The root class is "node_base"
* The classes in the stack vary depending what IO needs to be done. Am example:
MQTT-Sensor`<br />
`    !-  NodeBaseI2c`<br />
`        |-  NodeBaseMqtt`<br />
`            |-  NodeBase`<br />

