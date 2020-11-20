## MQTT-LCP Node Messages
## Node Messages

NODE messages are targeted directly to a node application, not to any attached hardware (like sensors, switches, etc).  There are two classes of NODE messages, responses and commands.

## Node Responses

When a node sends a request type command it expects a command response.  The request to generally targeted to a specific port attached to a specific node.  The response to the request is directed back to the requesting node using the "responde-to" data item in the request message body. The requesting node can then decide what actions are needed if a desired action has been taken, if an error has been reported or no response is received at all.


## Supervisor Commands

With several computers running on the layout it is helpful to have a bit of automated control of the computers.  Especially with the Raspberry PI's and their clones.  It is important for these computers that they be shutdown cleanly.  Unlike ESP32s and Arduinos, "Pulling the plug" on a PI is a bad idea.

There are two control commands a throttle can send to nodes: Shutdown, and Reboot:

### Shutdown

In order to have clean shutdown of all computers on the layout, each node application should subscribe to the shutdown message. Upon receipt, the application should save any data needed, close any open files, then do a clean exit.

In addition, each computer running MQTT-LCP node aplications should also run a separate supervisor node application.  This application would also subscribe to the shutdown message and upon receipt wait a bit (15-30 seconds) and then issue the appropriate system shutdown command.  

On Linux:<br />`sudo shutdown -h now`<br />On Raspbian:<br />`sudo halt`<br />  

Shutdown:<br />
Request: `cmd/trains/node/all/reg`<br />
Body: `{"command": {"version": "1.0", "timestamp": 1590520093, "session-id": "req:1590520093",`<br />
`"node-id": "*all",`<br />
`"state": {"desired": "shutdown"}}}`<br />

> No response is expected from a shutdown or reboot command request, therefore no "response-to".

### Reboot

If a layout has a dashboard node application running or a throttle that has a dashboard screen it would be possible to see that status of all nodes applications on the layout.  If a node application is not "pinging" the first response would probably reboot the computer that is hosting the node application in question. "When in doubt, reboot".

To reboot a layout connected computer remotely via MQTT-LCP messaging, it of course must be running and have its supervisor application running.  This is the application mentioned above that shuts down the computer.  This supervisor application would should also respond to a reboot request and execute the system reboot command:

On Linux:<br />`sudo shutdown -r now`<br />On Raspbian:<br />`sudo reboot`<br />

Reboot:<br />
Request: `cmd/trains/node/bayside-switches/reg`<br />
Body: `{"command": {"version": "1.0", "timestamp": 1590520093, "session-id": "req:1590520093",`<br />
`"node-id": "bayside-switches", `<br />
`"state": {"desired": "reboot"}}}`<br />

> The reboot topic is directed to a specific node, not "all"