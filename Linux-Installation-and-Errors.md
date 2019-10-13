# A. Installation on Linux
This guide includes notes regarding installation on Linux and, specifically, on Raspberry Pi.

My Linux knowledge is limited, so I'd welcome any additional clarifications to this page from you Linux users out there! Here are the basics:

## A.1 - Update Node
Check your 'node' version. From a command prompt, enter 'node -v' . I've heard that there are problems getting the plugin to work if node is less than version 7.  Testing and development of this plugin was done using Node 8.6.4 and I recommend you use the 8.x.x series of node. You can get an updated node from here: www.nodejs.org

BUT CAUTION - As of April 2018,  I have also had problems getting homebridge to work if Node 9.x.x or 10.0.1 are used. So really, just use the 8.x.x series and save yourself the headache!

## A.2 - Be sure to Install libavahi-compat-libdnssd-dev First!
Homebridge and its HAP-NodeJS component makes use of Apple's Bonjour technology. You *must* perform the following installation of a Bonjour compatible support package to get this to work!

          sudo apt-get install libavahi-compat-libdnssd-dev

## A.3 Then Install Homebridge 

The next step is to install Homebridge using the following command. Make sure that installation completes without any errors. 

          sudo npm -g install --unsafe-perm homebridge

Once Homebridge installs, enter "homebridge" from a command line. If Homebridge installed correctly, you will see a brief "No plugins found" warning message followed by the display of a large QR code and PIN code (by default, the PIN is 031-45-154).  If you reach this stage, you are ready to install plugins.

If you do encounter errors installing HomeBridge, please check out the "Installation Problems" section below. 


## A.4. Install the Plugin

          sudo npm -g install homebridge-homeseer-plugin-2018

# B. Starting HomeBridge (and HomeSeer) at Boot!

## B.1 Starting HomeBridge at boot

[This section can use additional clarification and cleanup! Edits welcome]

I prefer to use the 'systemd' method of staring HomeBridge.

Note that when starting homebridge using 'systemd' you won't see any of the 'normal' homebridge startup and warning messages, so you will have to pair homebridge to your iOS device using the PIN code method, rather than the QR code. Also, its very important that you have permissions set properly on your homebridge directory. See section C, below.

This section should be read as a 'supplement / update / additional hints' to the tutorial for starting homebridge using systemd which is set out at: https://github.com/nfarina/homebridge/wiki/Running-HomeBridge-on-a-Raspberry-Pi#running-homebridge-on-bootup-systemd (the "nfarina tutorial")  

The nfarina tutorial references using both defaults file placed in /etc/defaults as well as a homebridge-service file in /etc/systemd/system.  I have found that the separate /etc/defaults file aren't really necessary - all the separate 'defaults' file really does is to set the location of homebridge's config.json file/directory and that can, instead, be set in the homebridge.service file as a command line option using -U. 



### Example homebridge.service

The following is an example of the homebridge.service file to be placed in /etc/systemd/system. This example assumes a user named 'homebridge' has been created (see tutorial link, above) and config.json is in the directory /home/pi/.homebridge
```
[Unit]
Description=Node.js HomeKit Server 
After=syslog.target network-online.target

[Service]
Type=simple
User=homebridge
ExecStart=/usr/bin/homebridge -U /home/pi/.homebridge
Restart=on-failure
RestartSec=10
KillMode=process

[Install]
WantedBy=multi-user.target
```
After you've created this file, execute the following sequence to start homebridge:

```
sudo systemctl daemon-reload
sudo systemctl enable homebridge
sudo systemctl start homebridge
```

You can then check for errors and confirm that homebridge is running by executing:

     sudo systemctl status homebridge

Note that if you are running HomeSeer on the same Raspberry Pi, you should set it up and execute its systemctl sequences to make sure it property starts *before* you execute the homebridge systemctl sequences


## B.2 Running HomeSeer on the same Raspberry Pi as Homebridge

You can also run HomeBridge on the same Raspberry pi as HomeSeer. To do so:

1. set up a homeseer.service file following instructions set out here: https://forums.homeseer.com/showthread.php?p=1305368&styleid=8?

1. You will want homebridge to start *after* homeseer, so in your homebridge.service file, you need to indicate that homebridge starts second. You can do this by including the homeseer.target designation in the After= line of homebride.service, and by setting an ExecStartPre = /bin/sleep 45 to cause a 45 second starting delay for homebridge in homebridge.service.  It shouldn't be necessary to do both, but for some reason that seems more reliable to me.

### homeseer.service startup and revised homebridge.service when both are on the same Pi


#### homebridge.service
The following is an example of the revised homebridge.service file which will delay the start of homebridge to give homeseer a chance to start up. This example assumes a user named 'homebridge' has been created (see tutorial link, above) and config.json is in the directory /home/pi/.homebridge
```
[Unit]
Description=Node.js HomeKit Server 
After=syslog.target network-online.target homeseer.target

[Service]
Type=simple
User=homebridge
ExecStartPre=/bin/sleep 45
ExecStart=/usr/bin/homebridge -U /home/pi/.homebridge
Restart=on-failure
RestartSec=10
KillMode=process

[Install]
WantedBy=multi-user.target
```

## B.3 Start up Homebridge and HomeSeer

     sudo systemctl daemon-reload

If running homeseer on the same Pi:

     sudo systemctl enable homeseer
     sudo systemctl start homeseer

The test if HomeSeer started properly. I.e., can you access its web interface.

If so, then start homebridge:

     sudo systemctl enable homebridge
     sudo systemctl start homebridge

You can then check of homebridge started properly by executing:

     sudo systemctl status homebridge

# C. Installation Problems

Many Linux installation problems with Homebridge and HomeSeer seem to relate to Linux file permissions. It can be helpful to change all of node's node_modules, the HomeSeer plugin, and homebridge file permissions to rwxrwxrwx. Assuming you installed node and all the modules in their default locations, try the following:

** Note, install the plugin first, then execute:

    sudo chmod -R 777 /usr/lib/node_modules

** The following assumes you are logged in as the user "pi" and your homebridge config.json file will be in its default location of /home/pi/.homebridge

    sudo chmod -R 777 /home/pi/.homebridge

Finally, if the previews steps didn't help, some users have reported that executing the following commands helped fix their installations:

     sudo npm install --unsafe-perm mdns     
     sudo npm rebuild --unsafe-perm

And then, some user's have reported that after trying everything above, a re-install of the plugin using the following two lines then resolved their problem. Don't know why this works, but its an easy "might as well try":

     npm -g uninstall homebridge-homeseer-plugin-2018
     npm -g install --unsafe-perm homebridge-homeseer-plugin-2018

In some cases, outdated cache information can cause problems after an update, so also try ...

     npm -g cache verify

## Miscellaneous
If you were unable to successfully install Homebridge, check out the wiki and issues section of the Homebridge site for additional information regarding installation on Linux. See: https://www.npmjs.com/package/homebridge and at  www.github.comhttps://www.npmjs.com/package/homebridge. If searching in the issues section, you'll also want to see closed out issues so be sure not to include "is:open" in the search field.



