#### MQTT-LCP Applications

# Deployment of MQTT-LCP Python Applications

Deploying MQTT-LCP applications may seem a bit confusing since it is a distributed system and there a lot of moving parts.  This guide will attempt to make deploying MQTT-LCP a bit easier.

* **Which computer?** 

The MQTT-LCP Python applications were targeted at deployment on the Raspberry PI family of computers.  However, since the code is Python 3 the applications should work well on other platforms. 

Consideration needs to given to what external ports are needed on the computer.  For example, MQTT-DCC-COMMAND uses USB to communicate with a DCC++ Arduino. MQTT-RAILCOM and MQTT-TURNTABLE also use USB ports. MQTT-I2C need access to I2C connections.  All the applications need Ethernet.  If you need wired Ethernet, that will also limit your choice of computers.   

* **What size computer is needed?** 

With small computers it is often the case that the bigger/faster the better.  But with the MQTT-LCP applications, they really don't need much horse power. A PI Zero or a PI Zero2 will run most of the apps adequately. However, if you load up several applications onto one computer there may be an issue with using the smaller PIs.  Moving up to a PI 3 or a PI 4 should be considered.

    Note: All references to "PI" should be interpreted as PI or PI Clone

* **Installation**

    * **Operating System** 

       There are many guides online on how to install a copy of the OS for a PI. Here are just a few notes:

       - Rapsberry Imager is a great tool to burn OS images to SD cards or USB drives for PIs.
       - On larger PIs consider using an USB boot drive. They are much faster than SD cards.
       - Use the latest version of the OS, currently (3/2023) it is Bullseye.
       - Install the full version of the OS, not the light version, even of the PI Zero.
       - Connecting a monitor and keyboard to the PI during installation speeds things up a bit. After installation is complete,you can turn off the desktop if you are running the PI headless.

    * **Prep for MQTT-LCP**

       - After the OS is installed please review [MQTT-LCP Install GUIDE](https://github.com/rphughespa/mqtt-lcp/blob/master/applications/python/misc/setup-pi-desktop.txt).  It is a simple text file.  
       - Download the guide to your new install. Then open it in an editor. 
       - As you follow the steps in the guide, you can simple copy/paste the commands into a shell terminal window.
       -There are a lot of steps, but with copy/paste they can be done quickly.
       - After you have completed your install and the computer is working as expected, clone the SD card or USB drive. This clone copy serves as a backup of your installation.  If you need to install another computer of the same type, simply use Raspberry Imager to burn the backup copy on to a new SD card or USB drive.

    * **Install MQTT-LCP Application**

      - Transfer a .tgz or .zip archive of the application you want to run on to the new computer,
      - Filezilla is a great tool for moving file onto PIs.
      - Create a folder to be the home for the MQtt-lcp APPS, "/home/pi/mqtt-lcp/apps"
      - Extract the application archive into this folder.  
        - For example, if you are installing MQTT-SUPERVISOR you should end up with: "/home/pi/mqtt-lcp/apps/mqtt-supervisor"
      - Edit the "config.json" to meet your needs. 
        - For our example, the file would be "/home/pi/mqtt-lcp/apps/mqtt-supervisor/bin/configure/config.json"
        - Pay special attention to the  "node/name". 
        - Each instance of an MQTT-LCP app must have a unique node name.
        - You can use the special macro "\*\*host\*\*" to insert the host name of the computer into the config information.
      - If the application controls devices like signals or switches, the information about these device can be kept in separate config files.  Just preface the file name with "device-" and the JSON loader will merge it into the config.json.
        - For a device at address 4, you could use: "/home/pi/mqtt-lcp/apps/mqtt-supervisor/bin/configure/device-4.json" 
      - Some apps use external data file, It is suggested to store them in "/home/pi/mqtt-lcp/data".
      - After installation, always test the apps from the command line.
        - For our example: "/home/pi/mqtt-lcp/apps/mqtt-supervisor/bin/mqtt-supervisor"
      - Any MQTT-LCP apps started from the command line can be stopped cleanly by typing "quit" at its command line prompt.
      - After the app has been tested at the command line and you want to start it at boot time, "sudo nano /etc/crontab" . Add an entry like this:
          "@reboot pi sleep 10 && cd /home/pi/mqtt-lcp/apps/mqtt-supervisor/bin && ./mqtt-supervisor &"
      - Reboot
      - Check the apps log file to make sure it start OK:
           "tail /var/log/mqtt-lcp/mqtt-xxx-supervisor.log"
        - Note: The some apps use there computer name in their MQTT client name. The xxx represent this information.

    * **Installing a System**

        The MQTT-LCP system consist of over a dozen applications.  It is very likely that anyone using the system will want to install multiple applications.  Here are some suggestions.

        - Core Applications

          There are some core functionality that most folks will want to deploy:

          - MQTT Broker

            All installations of MQTT-LCP require a MQTT broker be available.  It can be a cloud based server of a local install.  The MOSQUITO server installs and runs very nicely on PIs, recommended.

          - MQTT-TOWER

            The MQTT-TOWER coordinates data information needed by other apps. Required if track side devices are being managed by other MQTT-LCP applications.

          - MQTT-DCC-COMMAND

            If any locos are to be controlled this application is required.

          - MQTT-WITHROTTLE-SERVER

            If any use of WiThrottle devices are, install this application.

          - MQTT-SUPERVISOR
        
            All computers running any MQTT-LCP application should also run MQTT-SUPERVISOR. Its primary function is to do a clean shutdown of the computer on which it is installed.

          There should be only be instance instance of these Core application (except MQTT_SUPERVISOR) on any layout.  They can be deployed to separate computers or they can all be run on the same computer if it is powerful enough.  A 2gb PI 4 would do nicely. In addition the the CORE apps, you could also run other apps on the same computer:

          - Mosquito
          - MQTT-SUPERVISOR
          - MQTT-TOWER
          - MQTT-DCC-COMMAND
          - MQTT_RAILCOM
          - MQTT-WITHROTTLE-SERVER

          And if the computer has a video screen your could also run:

          - MQTT-DISPATCHER

          One PI running all the core apps of the system.

        - Device Applications

          The other applications in MQTT-LCP deal with devices.  Deploy them as needed.

          - MQTT-THROTTLE
          
            Deploy it on a PI with a screen.  The PI 7" touch screen works well.  Each instance allow two locos/consists to be controlled at the same time.  Multiple copies of the app can be deployed on the layout.

          - MQTT-TURNTABLE

            Can be deployed an a computer with a USB port. A PI 3 to 4 works.

          - MQTT-I2C

            Several of these may be deployed, mainly because limits on the length of the I2C wiring. Let's say a layout has a passenger station with a number of turnouts with switch motors to be controlled and a freight that also has a number of turnouts.  You might choose to deploy one computer near each location.  A PI 4 or even a PI 3 would be overkill for these tasks.  A PI Zero2, PI Zero, or even an RP2040 Pico W micro controller might be a better fit. 
