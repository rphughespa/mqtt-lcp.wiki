# MQTT-LCP Samples MQTT-REGISTRY

## MQTT-REGISTRY

The MQTT-REGISTRY is a mutl-facted application.  Unlike the other, more single-focused node applications, the MQTT-REGISTRY provides many services to the other nodes.  The MQTT-REGISTRY does not deal with hardware.  It only provides data services.

### Reports

As its core, the MQTT-REGISTRY can be considered a database server.  But, unlike a SQL database server, the data requests are sent to MQTT-REGISTRY via MQTT-LCP messages and the responses are returned as JSON payload in MQTT-LCP messages.

The command/request message to retrieve data is a "desired" state "report" request.  The metadata property "type" denoted which report is requested. 

The data used to fulfill the report request is read from persistent store on the server hosting the MQTT-REGISRTY application.  In the initial release, the data is stored as JSON files.  In a future, a database might be used. 

Here are the type of reports that are served from persistent storage:

* **layout** : <br />Definition of track segments used to build layout maps.
These data items are used to draw a panels that visually describe a layout. Each individual item contains information about how to draw a small portion of the layout: draw a vertical line, draw a horizontal line, draw a turnout, etc. Also attached to the drawing instruction are the metadata names for the block or turnout described.  The individual items are also assigned a column number and a row number so that they can be placed in a grid for display.

* **roster** : <br />A list of locos on the layout. Each loco used on the layout has it own entry describing particulars such as DCC id, a name and a description. Also included is a list of functions supported.  The initial release of MQTT-REGISTRY stores this data on the MQTT-REGISTRY computer.  A future release will synchronize, this data with the roster from JMRI. The REST interface to DecoderPro will be used.  This will make the JMRI roster data the master copy for both systems.

* **sensors**: <br />A list of the various sensors on the layout. The name and the topics associated with the sensor are returned along with the name, description, and sensor type.

* **signals** : <br />List of signals deployed on the layout. The report response items details the name of the signal along with the topics used to manipulate the signal and the sensor subscription topic.

* **switches** : <br />A list of track turnouts and other switches.  Like the signals, each switch item in the response contains the name of the switch and the topics for manipulation and sensor.

* **warrants** :<br />A of warrants.  Each warrant describes the turnouts and blocks needed to be traversed to have a loco travels from one point on the layout to another.  Warrants are targeted to automated operation of the layout.

Although the report information is mostly static information, some reports will contain dynamic data like the current state of the turnout or sensors at the time the report is requested.

### DASHBOARD

There is also one report generated that uses dynamic information, the dashboard.

* **dashboard** : <br />A collection of last ping times from nodes: who is up and running and who is not. The dashboard report is intended to be used to monitor the health of the computers running on the MQTT-LCP network.  Periodically (every few seconds) each node application publishes a "PING" message.  The MQTT-REGISTRY subscribes to these messages.  It builds a tables of who is reporting a "PING" and when the last "PING" was received.  If a "PING" has not been received in a certain period of time, the app is marked in error. The dashboard is published periodically listing all nodes on the network and their "PING" status.   

### Fastclock

Another periodic publication is the Fastclock message

* **fastclock** : <br />The fastclock message contains both the current date/time information but also a "fastclock" time and date.  The fastclock runs faster that real time by a specified ratio. Fasttime can be paused, reset to the current time, or resumed via standard command request messages.

### Monitoring

In order to to produce report that have real time data, the MQTT-REGISTRY subscribes to various messages:

* **PING** : <br /> Every node application publishes a "PING" message on periodically.  The frequency of the "PING"s is configuable on a per node basis.  "PING"s are used to produce the "DASHBOARD" report.

* **SENSOR** : <br /> Sensor message note the change of state of items on the layout. MQTT-REGISTRY uses thsi information to enhance the "TURNOUT", "SENSOR" and "SIGNALS" report.

* **INVENTORY** : <br /> When the MQTT-REGISTRY application first receives a "PING" from an node application the registry application will publish an "INVENTORY" message directed to the newly recognized node application. In response to the "INVENTORY" request, the node application responds with an inventory list of the sensors, switches it manages. 



