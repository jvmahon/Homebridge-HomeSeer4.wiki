# Thermostat Setup - Config.json 

Support has been added for Z-Wave Thermostats. This implementation assumes your HomeSeer thermostat users separately referenced control devices for setting the heating and cooling temperatures,  You can add a Thermostat by including an entry in the accessories section of your config.json like so:

```
{
"type":"Thermostat", 
"name":"Living Room", 
"ref":5,                        // Identifies the HomeSeer Device that reports the current room temperature
"heatingSetpointRef":6,         // Identifies the HomeSeer Device that controls heating temperature
"coolingSetpointRef":9,         // Identifies the HomeSeer Device that controls cooling temperature
"controlRef":4,                 // Identifies the HomeSeer Device that selects mode:  Off/Heating/Cooling/Auto
"stateRef":7,                   // Identifies the HomeSeer Device that reports the actual operating mode (Off/Heating/cooling)
"temperatureUnit":"F"           // Identifies the temperature units ("F" or "C") in which your HomeSeer System displays temperature data.

}

```
	
where:

"ref" is the current temperature device; 

"setPointRef" is the target temperature device, 

"controlRef" is the device to select the heating mode (Off, Heat, Cool, Auto), and 

"stateRef" is the device that reports the working state of the system ("Off", "Heating", "Cooling"). 

The "temperatureUnit" setting is the unit used by your HomeSeer configuration.  Your iPhone's temperature unit is determined by the iPhone's system settings. 

You may also specify an optional humidity sensor via "humidityRef" and optional device to control relative humidity using "humidityTargetRef".

See below for the parameters to be set in your homebridge config.json file to create a Thermostat device. You should NOT include comments (the '//' part and text following '//') in the actual config.json file -- those comments are here just to explain the purpose of the various parameters, but including comments in an actual config.json file will generate an error!

***

```

{
"type":"Thermostat", 
"name":"Living Room", 
"ref":5,                        // Identifies the HomeSeer Device that reports the current room temperature
"heatingSetpointRef":6,         // Identifies the HomeSeer Device that controls heating temperature
"coolingSetpointRef":9,         // Identifies the HomeSeer Device that controls cooling temperature
"controlRef":4,                 // Identifies the HomeSeer Device that selects mode:  Off/Heating/Cooling/Auto
"stateRef":7,                   // Identifies the HomeSeer Device that reports the actual operating mode (Off/Heating/cooling)
"temperatureUnit":"F"           // Identifies the temperature units ("F" or "C") in which your HomeSeer System displays temperature data.

}

```

***
