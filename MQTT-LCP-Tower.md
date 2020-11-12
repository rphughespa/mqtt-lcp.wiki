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