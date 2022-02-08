# Welcome to the homebridge-homeseer wiki!

This is a placeholder for an updated plugin for HomeSeer 4.

If you're looking for help, please also review the entire ReadMe page at https://www.npmjs.com/package/homebridge-homeseer4-plugin. There's a lot of information there that isn't repeated in the wiki pages.

# Index Of Wiki Pages

## 1. Installation of HomeBridge and Plugin

* Update - The Homebridge wiki has added updated instructions to install HomeBridge in Windows, Linux, and other platforms. You might want to check out those instructions for other installation options (and they may be more up-to-date for Linux and other platforms). See https://github.com/nfarina/homebridge/wiki

* Also, I've heard this configuration interface can be useful for HomeBridge (I haven't tested it myself, but you may want to check it out) -I suggest making sure you have the "basic" HomeSeer plugin working before adding this). See https://github.com/oznu/homebridge-config-ui-x

* [[Windows 10 Installation and Common Errors Installing on Windows | Windows 10 Installation]]

* [[Linux Installation and Common Errors Installing on Linux | Linux Installation and Errors]]

** Recommendation - I recommend you install HomeBridge and the plugin on the same computer that you use for running HomeSeer. You'll get better performance that way.  Homebridge and the plugin use extremely little processing power and you'll likely find that the delay and processing power of communicating over a network to a separate Homebridge box is likely greater than if you just have it all on one system. That being said, its a difference of fractions of a second -- I've done both and you'll get good performance either way.

### 1.1. Updating The HomeSeer Plugin
From time-to-time, you may want to update the Homebridge-Homeseer4-Plugin to the latest version. This is done through the npm update command. To update the plugin, simply enter the following at a command prompt:
`````
npm -g update
`````
Note that this will update all of your npm modules (including those unrelated to Homebridge and this plugin). If you want to update only the homeseer plugin, then enter:
`````
npm -g update homebridge-homeseer4@latest
`````

From time-to-time, I've noticed that npm doesn't do an update even though it should. So if you know there is another version available, you run the update, and nothing happens, re-run the install command and re-install over the 'old' version.
`````
npm -g install homebridge-homeseer4@latest
`````

To check which version you currently have installed, run the command:
`````
npm -g list --depth=0
`````

## 2. Configuring HomeSeer - Enable the HomeSeer ASCII Commands Interface Port! Use a Static IP Address!

### 2.1 Turn on ASCII Interface

The plugin requires that you enable the HomeSeer ASCII Port interface. To do so, the "Enable control using ASCII commands" box must be selected on the HomeSeer "Network" settings page. From the "Tools" menu on the HomeSeer web page, select the "Setup" sub-menu  and then the "Network" tab on the web page that appears. After making this change, **You must re-start HomeSeer** or the interface won't enable.  Be sure to also keep the JSON interface enabled.

![](https://github.com/jvmahon/homebridge-homeseer4/blob/master/docs/Setup/ASCII%20Interface.PNG)

### 2.2 Use a Static IP Address
It is strongly recommended that your HomeSeer system use a static IP address. If you don't do this, there's a chance that if HomeSeer reboots, it could be assigned a different IP address invalidating the IP address you put in your config.json.

## 3. Setting Up Your Config.json file

First, consider whether you will need to run a single instance of Homebridge, or multiple. See [[Running Multiple Instances of Homebridge]] for guidance on this issue.

[[Setting Up Your Config.json file]]

And for reference, take a look at the sample configuration file config.sample.json located here: [Sample Configuration Files](https://github.com/jvmahon/homebridge-homeseer4/tree/master/config),  but note that the sample configuration file has what looks like comments in the file (lines beginning //). Your actual config.json file must delete all comments - they aren't allowed!

### Supported Device Types which can be identified in Config.json include:

| <u>Category                                  	|                      	|                     	|                  	|
|-------------------------------------------	|----------------------	|---------------------	|------------------	|
| <b>Lights and Switches                       	| Lightbulb            	| Switch              	| Outlet           	|
| <b>Doors, Windows, Locks and Security Types: 	| Lock                 	| Door                	| GarageDoorOpener 	|
|                                           	| Window               	| WindowCovering      	| SecuritySystem (HomeKit Alarm Type)   	|
| <b>SensorTypes:                              	| CarbonMonoxideSensor 	| CarbonDioxideSensor 	| ContactSensor    	|
|                                           	| HumiditySensor       	| LeakSensor          	| LightSensor      	|
|                                           	| MotionSensor         	| OccupancySensor     	| SmokeSensor      	|
|                                           	| TemperatureSensor     |                     	|                  	|
| <b>Heating and Cooling                       	| Thermostat           	| Fan                 	|                  	|
| <b>Miscellaneous                             	| Valve                	|                     	|                  	|

<b>Notes on specific types:

* [[Easy Configuration of ZWave Dimmers and Light Switches]]

* [[Setting Up the SecuritySystem Type]]

* [[Thermostats]]

* [[Garage Door Openers]]

* [[Contact Sensor Icon Type (Door, Window, etc.)]]

* [[Water Valves]]

* [[Energy Meters]] - How to "fake" an energy / watts meter type.


For those interested, a listing of all config.json device parameters (on a per-device-type basis is provided here: [[Listing of all Device Configuration Parameters | Config.json Settings]]. At present, its not well documented.

*Pay Close Attention During First Run Startup*: Be sure to pay attention to the screen messages displayed during HomeBridge startup -- particularly watch for messages displayed in red (which I've usually used when I stop further processing) or yellow(which I usually use for warnings). 

## 4. Running HomeSeer Events

See [[Running HomeSeer Events]]

## 5. Starting HomeBridge at Boot Time

* [[Automatically Start HomeSeer and Homebridge at Windows Startup]]

* A Linux tutorial on starting HomeBridge at boot time can be found here: https://timleland.com/setup-homebridge-to-start-on-bootup/


## 6. Solutions to Some Common Errors

[[Devices Not Appearing or Updating After A Change to Homebridge or config.json]]

## 7. Advanced Features

* [[Using GeoFencing in HomeSeer]]

* [[Supporting non  ZWave Devices and Plugin values by Mapping to a Virtual HomeSeer Device]]








