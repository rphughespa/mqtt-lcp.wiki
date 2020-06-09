# MQTT-LCP Samples MQTT-SUPERVISOR
## MQTT-SUPERVISOR

The MQTT-SUPERVISOR is a special purpose node application.  It should be installed and run on all node computers that run a "real" operating system (not Arduino or ESP32).

The MQTT-SUPERVISOR responds to two messages: SHUTDOWN and REBOOT.  

When a SHUTDOWN message is received, the MQTT-SUPERVISOR node app executes the operating system shutdown command: "sudo halt", "sudo shutdown -h now", etc.

When a REBOOT message is received, the MQTT-SUPERVISOR application executes the operating system  reboot command: "sudo reboot", "sudo shutdown -r now", etc.
