# MQTT-LCP Samples MQTT-SENSOR

## MQTT-SENSOR

The MQTT-SENSOR is a very straight forward application.  It simply monitors hardware sensor devices and publishes "SENSOR" data message when the state of the sensor device changes.

Which sensor can be monitored?  Virtually anything that has an electrical connection that can be read by the application.  I2C based devices are a means by which hardware devices can be read.  Either direct I2C connections, such as an I2C based RFID tag reader or via an indirect I2C to 5v IO connected devices like a coil block detector could act as sensors. 

A USB connected device, like a RailCom detector with a USB interface, could also be used as a sensor.