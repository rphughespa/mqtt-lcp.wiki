# MQTT-LCP Samples Setup Testing
##  Setting up a Test Environment

To test the MQTT-LCP sample node applications you will to setup and environment.

* Set up the MQTT-Broker
  * Install a MQTT broker applications.
    * Install Mosquitto
      * Good practice to set up a user and password for the client nodes to use
    * Install mosquitto-clients utiity applications.
    * use mosquitto-sub, mosquitto-pub to test your broker
* Initialize one or more Raspberry PIs. A sample guideline outlining thep steps is located in the misc folder.
    * The guide has a lot of steps but you only need to do the spets once.  After you have one PI running, just clone the SDCARD to create others.
* Install the samples applications.  Suggest using the directory tree:
  * "/home/pi/mqtt-lcp/lib"
  * "/home/pi/mqtt-lcp/mqtt-sensor", etc 
* In each application there is a "test.sh" scripts that will generate messages for the apps to act on.

