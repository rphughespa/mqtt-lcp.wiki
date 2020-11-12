# MQTT-LCP Command Station

## Command Station

The MQTT-LCP Command Station hosts the application node that interfaces MQTT-LCP message protocol with the DCC messaging needed to control locos.

[[https://github.com/rphughespa/mqtt-lcp/blob/master/images/mqtt-lcp-command-station.png|alt=mqtt-lcp-command-station]]

* MQTT  LCP Command Station : A RPI4 that provides command station functionality
* * Mqtt DCC Command - An application node that receives throttle commands via MQTT LCP messaging.  The node translates those commands into one needed by two different backends that drive DCC out to the track:
* * * DCC++ Backend - Interfaces via USB to an Arduino running DCC++ software.
* * * WiThrottle Backend - Makes WiThrottle client connection to a WiThrottle server that in turn drives DCC out to the track.  One client connection is made to the WiThrottle server for each throttle connection made to the MQT DCC Command node.  
