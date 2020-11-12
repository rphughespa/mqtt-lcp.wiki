# MQTT-LCP Tower

## Control track side devices

A MQTT-LCP Tower computer host one or more application nodes that interface MQTT-LCP messages with various switches and sensor connected to the tracks.

[[https://github.com/rphughespa/mqtt-lcp/blob/master/images/mqtt-lcp-tower.png|alt=mqtt-lcp-tower]]

* MQTT LCP Tower : Controls various track side devices.  A layout will generally have mode than one tower computer in its deployment.
* * MQTT Servo - Application node that controls I2C connected servers for turnouts
* * MQTT Switch - Application node that controls switch motors via 5v IO logic connected to an I2C interface.
* * MQTT Sensor - Application node that responds to various 5v IO sensors connected to an I2C interface.
* * MQTT Signal - Application node that control signal light via 5v IO logic connected to an I2C interface.
* * MQTT Railcom - Application node that responds to Railcom messages received via USB interface.
* * MQTT RFID - Application node that responds to RFID messages received via I2C interface.
* * MQTT Dispatcher - Application that supports train movement control via warrants.

Notes:

Although the tower computer can run many different application nodes at the same time, in the real world there is a limitation on how many devices can actually be connected to a RPI4 at the same time.  Out of the box, the RPI4s support a single I2C bus. Other buses can be established using GPIO pins.  To keep some sanity, only one application node should "own" any single I2C bus at a time. Therefore, depending on individual needs, the logic from multiple nodes may have to be combined into fewer, multiple purpose nodes.  For example, a common tool used for adding 5vIO logic to a RPI4 is a device call a port expander.  A popular device is the MCP23017 which has 16 IO ports.  It is easy to host 4-8 of these on a single RPI4 I2C bus. Thus yielding 64-128 IO ports.  With that many ports available on one bus, combining the application nodes that use 5v IO logic into a single application might make sense.