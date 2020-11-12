# MQTT-LCP Bridge

## Interface to other protocols

The MQTT-LCP Bridge computer hosts several application nodes that connect the MQTT-LCP protocol with other model railroad protocols.

[[https://github.com/rphughespa/mqtt-lcp/blob/master/images/mqtt-lcp-bridge.png|alt=mqtt-lcp-bridge]]

* MQTT LCP Bridge - Bridges MQTT LCP to other model railroad protocols
* * MQTT LCC Bridge - Converts simple LCC switch and sensor messages to/from MQTT LCP 
* * MQTT Loconet Bridge - Converts simple Loconet switch and sensor messages to/from MQTT LCP 
* * MQTT Withrottle Server - Allows WiThrottle clients throttles to connect and converts WiThrottle messages to/from MQTT LCP messages.
