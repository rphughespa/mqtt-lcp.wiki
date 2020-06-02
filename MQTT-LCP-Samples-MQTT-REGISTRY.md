# MQTT-LCP Samples MQTT-REGISTRY

## MQTT-REGISTRY

The MQTT-REGISTRY is a rather mutl-facted applications.  Unlike the other node applications, the MQTT-REGISTRY provides many services to the other nodes.  The MQTT-REGISTRY does not deal with hardware.  It only provides data services.

As its core, the MQTT-REGISTRY can be considered a database server.  Unlike a SQL database server, the dat request are sent to MQTT-REGISTRY via MQTT-LCP messages and the responses are returned as JSON payload in MQTT-LCP messages.

The command/request message to retrieve data is a "report" "desired" state request.  The metadata property "type" denoted which report is requested. 

The data used to fulfill the report request is read from persistent store on the server hosting the MQTT-REGISRTY application.  In the initial release, the data is stored as JSON files.  In a future, a database might be used. 

Here are the type of reports that are served from persistent storage:
