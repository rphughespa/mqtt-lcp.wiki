#### MQTT-LCP Application

# MQTT-TOWER

MQTT-TOWER provides track side functions for other applications. It collects information from applications and disseminates it to the layout.

* **INVENTORY** : MQTT-TOWER maintains a dynamic inventory of all the track side devices.

  It builds this list by querying other applications on the layout.

  The MQTT-TOWER subscribes to all "PING" messages published by applications on the layout.  When a new application is seen, or if an application has rejoined the layout, the MQTT-TOWER will publish an INVENTORY request message to the application.

  When an application receives an INVENTORY request it responds with a list of the trackside devices it controls. The MQTT-TOWER application adds this data into a consolidated INVENTORY.
adds

  This process is repeated for all applications.

  Within a few seconds of power up, The MQTT-TOWER's inventory contains information for all trackside devices.

  Applications, like throttles, need to know what track side devices exist on the layout.  They send the MQTT-TOWER a request to report its inventory either in full or by category (SWITCHES, SIGNALS, etc).

* **DASHBOARD** The application stores a summary of the PING messages it receives. Periodically, the application publish out a data BROARDCAST message list all application on the layout and whether they have PING'd recently.

* **FASTCLOCK** : The application periodically publishes a FASTCLOCK message that contains both the current time and also the "fast time".

* **AUTO-SIGNALS**: When enabled (see MQTT-DISPATCHER), the MQTT-TOWER applications will control certain signals on the layout based on a set of rules contained in a JSON file.  Each signal that is to be controlled will has it own rule file.  In the rule file will be a set of rules that contain one of more conditions. Each rule is associated with a signals aspect state.  

A condition will be a simple, testable, condition on the layout.  A condition could be "BLOCK 12 is CLEAR". or "SWITCH OAK is THROWN".

A rule will contain one or more conditions.  If each condition is TRUE, then the rule is TRUE (the conditions are "AND" together.  

There can be multiple rules for the same signal state. The rules are "OR" together.  
The rules are evaluated in sequence and the first rule that evaluated "TRUE" is acted on.  If no rule tests "TRUE", then the signal is set to the "STOP" aspect.

[Please see the WIKI for more information](https://github.com/rphughespa/mqtt-lcp/wiki)