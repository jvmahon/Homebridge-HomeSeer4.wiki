(This is a work in progress!)
# A. Start with the Example config.json files!
A good starting point to setting up the config.json file is the examples found at: https://github.com/jvmahon/homebridge-homeseer4/tree/master/config .
There are two sample files there:

1. "config.simple.json" - This is the simplest 'minimal' file for setting up devices. I generally recommend people start with this file (rename it to config.json). Devices are set up by adding them to group arrays as a comma-separated list of HomeSeer references. For example, if you had two lightbulbs with homeseer references 200, and 210 and two thermostat with root devices 128 and 1100 you would add them as shown below. **NOTE: Thermostats are added using their HomeSeer 'root' device reference number, while other devices use the device's reference number directly, not the 'root' device.**

`````	
			"Fans": 	[],
			"GaragedDoorOpeners": 	[],
			"Lightbulbs": 	[200, 210],
			"lightbulbs": 	[],
			"Locks": 	[],
			"Thermostats": 	[128, 1100],
			"Outlets": 	[],
			"Switches": 	[],
			"Windows": 	[],
			"WindowCoverings": 	[],
			"CarbonDioxideSensors": 	[],
			"CarbonMonoxideSensors": 	[],
			"ContactSensors": 	[],
			"HumiditySensors": 	[],
			"LeakSensors": 	[],
			"LightSensors": 	[],
			"MotionSensors": 	[],
			"OccupancySensors": 	[],
			"SmokeSensors": 	[],
			"TemperatureSensors": 	[],
			"SecuritySystems": 	[],
`````


2. "config.complex.json" should be used by most people who need to customize the settings of devices a bit more. As with config.simple.json, the "complex" file gets renamed as config.json and placed in your homebridge directory. The config.complex.json also shows how devices can be added by detailing them individually as entries in the "accessories" rather. Adding devices using the "accessories" group method allows a much higher degree of cutomization of thier parameters, including, e.g., setting particular on and off values used by bulbs, switches, and outlets as well as values used by various sensors.


# B. Set HomeSeer to Display Reference Numbers!
In order to set up the config.json file needed to use this plugin, you will first need to set HomeSeer to display the Home Seer Device Reference numbers. From the HomeSeer "Tools" menu, choose "Setup". Then choose the "Custom" tab and click the check box next to "Show Device Reference Number on Device Management Page (for developers)." setting.

# C. Formatting Must Be Precise!
Note: Be very careful how you set up this file! A common error is extra or missing commas. Note that the last item in the "Accessories" group should NOT have a comma after it. See the example files.

# D. No Comments in config.json
Though the example files have some commments in them (starting with two slashes //), you cannot have any in your final file!

# E. Check the File using jsonLint!
It is very strongly recommended that after any change to your config.json file, you check it by pasting the comments into the JSON format checker found at: https://jsonlint.com/

# F. Explanation of Some Common config.json parameters

## F.1. Changes from homebridge-homeseer-plugin-2018 


can_dim - Previously, for dimmable / speed adjustable devices, a user would specify a "can_dim":true value in the accessories entry for Lightbulbs and Fans. This is no longer used!.



Garage door openers now only require that the "main" HomeSeer reference and obstruction sensor reference be specified. See example configuration files.

uuid_base - Generally speaking, you no longer need to specify this parameter for Accessories. The plugin will now automatically set it to the string "Ref" + the device reference number. The only time you need to manually set it is if you use the same HomeSeer reference for two or more Accessories (It is possible you could use the same HomeSeer reference number to, e.g., make a lock appear as both a lock and a switch, but other than these odd types of use cases, this should virtually never happen). You should continue to specify uuid_base for Events.

## F.2. Platform options
(Further clarification of this section is needed.)

```
"platform": "HomeSeer",             // Required
"name": "HomeSeer",                 // Required
"host": "http://yourserver",        // Required
"ASCIIPort":11000                   // Optional - Defaults to 11000. This is the TCP/IP Port for ASCII control interface. Used for Instant Status. Must match setting on "Tools" -> "Setup" -> "Network" tab of HomeSeer.
"login":"default",            // Required - your HomeSeer login specified on HomeSeer's Tools -> Setup -> Network page.
"password":"default",            // Required - your HomeSeer password specified on HomeSeer's Tools -> Setup -> Network page.
```

## F.3. You Should include Username / Password

Note that there is a new requirement to specify your HomeSeer login and password in your config.json file. If you do not do so, then"default", "default" will be used.

