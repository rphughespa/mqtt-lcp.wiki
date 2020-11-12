# MQTT-LCP Broker

## Central Server

The MQTT-LCP Broker computer hosts two core application needed by the other nodes.

[[https://github.com/rphughespa/mqtt-lcp/blob/master/images/mqtt-lcp-broker.png|alt=mqtt-lcp-broker]]

* MQTT LCP Broker : A PI4 running two different software applications:
* * Mosquitto - An freeware MQTT broker.
* * MQTT Regsitry - A central data storage/distribution application node.  Persists data and distributes data to other nodes. Alos responsible for node discovery.
