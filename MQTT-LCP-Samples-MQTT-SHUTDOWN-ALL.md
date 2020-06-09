# MQTT-LCP Samples MQTT-SHUTDOWN-ALL
## MQTT-SHUTDOWN-ALL

The MQTT_SHUTDOWN-ALL application is a simple app meant to be run from a command line.  The application simply publishes out a "SHUTDOWN" message that the node applications subscribe. When received, the node application do a clean exit.  

Some node application, the MQTT-SUPERVISOR nodes, execute a full shutdown of their operating systems.  

After this shutdown, it is safe to power off the node computers.