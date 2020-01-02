# Thermostat Setup - Config.json 

## Simplified Setup
The plugin now supports a greatly simplified method of setting up thermostats. Simply list each thermostat's root device in the array "Thermostats": [] shown in the sample configuration file config.simple.json.

You can also list it in the "accessories" section by the root device using the following entry (where 1234 is the HomeSeer reference number for the root device)
{"type":"Thermostat", "ref":1234}

## Customized / Complex Setup

You may also set up Thermostats as "type":"Thermostat" in the "accessories" section of your config.json. This implementation assumes your HomeSeer thermostat users separately referenced control devices for setting the heating and cooling temperatures,  


You can add a Thermostat by including an entry in the accessories section of your config.json like so:

```
{
"type":"Thermostat", 
"name":"Living Room", 
"ref":5,                        // Identifies the HomeSeer Device that reports the current room temperature
"heatingSetpointRef":6,         // Identifies the HomeSeer Device that controls heating temperature
"coolingSetpointRef":9,         // Identifies the HomeSeer Device that controls cooling temperature
"controlRef":4,                 // Identifies the HomeSeer Device that selects mode:  Off/Heating/Cooling/Auto
"stateRef":7,                   // Identifies the HomeSeer Device that reports the actual operating mode (Off/Heating/cooling)
}

```
	
where:

"ref" is the current temperature device; 

"heatingSetPointRef" is the target heating temperature device, 

"coolingSetPointRef" is the target heating temperature device, 

Note - if your system only supports heating, you should only set "heatingSetpointRef"; similarly,  if your system only supports cooling, you should only set "coolingSetpointRef"

"controlRef" is the device to select the heating mode (Off, Heat, Cool, Auto), and 

"stateRef" is the device that reports the working state of the system ("Off", "Heating", "Cooling"). 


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
}

```

***
