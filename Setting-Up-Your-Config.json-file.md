(This is a work in progress!)
# A. Start with the Example config.json files!
A good starting point to setting up the config.json file is the examples found at: https://github.com/jvmahon/homebridge-homeseer/tree/master/config .
There are three files there:

1. "config.lights.json" - This is the simplest 'minimal' file for setting up lightbulbs. I generally recommend people start with this file and then later add an 'accessories' section for other device types (don't forget to put a comma after the "lightbulbs" line when you insert the accessories block). An example 'accessories' section can be seen in file #2.

2. "config.sample.json" should be used by most people who have devices in addition to lights. The file contains examples on setting up each supported device type.

3. "config.old_platform_support.json" is for users who want to run the homebridge-homeseer-plugin-2018 in parallel with the 'old' jrhubott plugin. Use the jrhubott plugin to support a movable Door, Security System, or Thermostat.

In these sample config.json files, I generally show each device with its 'minimal' settings, as well as with its optional parameters set.

# B. Set HomeSeer to Display Reference Numbers!
In order to set up the config.json file needed to use this plugin, you will first need to set HomeSeer to display the Home Seer Device Reference numbers. From the HomeSeer "Tools" menu, choose "Setup". Then choose the "Custom" tab and click the check box next to "Show Device Reference Number on Device Management Page (for developers)." setting.

# C. Formatting Must Be Precise!
Note: Be very careful how you set up this file! A common error is extra or missing commas. Note that the last item in the "Accessories" group should NOT have a comma after it. See the example files.

# D. No Comments in Config.json
Though the example files have some commments in them (starting with two slashes //), you cannot have any in your final file!

# E. Check the File using jsonLint!
It is very strongly recommended that after any change to your config.json file, you check it by pasting the comments into the JSON format checker found at: https://jsonlint.com/

# F. Explanation of Some Common config.json parameters

## F.1. Changes from jrhubott/homebridge-homeseer plugin
Config.json files for the jrhubott/homebridge-homeseer plugin included support for the specifying the following device configuration parameters in the config.json file: "onValues", "offValues", "LockSecuredValues", "LockUnsecuredValues", and "LockJammedValues." These configuration settings are no longer necessary and have no function in this HomeSeer plugin. Instead this plugin uses the standard Z-Wave values for these settings. If a specific use case exist for implementing these settings (or if the plugin doesn't work without them for your Z-Wave device), please indicate that as an issue and I'll consider adding support in a future revision.

can_dim - Previously, for dimmable / speed adjustable devices, a user would specify a "can_dim":true value in the accessories entry for Lightbulbs and Fans. This is no longer necessary for Z-Wave devices as the plugin now looks at the HomeSeer device type to determine if the LightBulb or Fan device is dimmable / speed adjustable. However, if can_dim is specified, it will override the automatic determination.

Garage door openers now only require that the "main" HomeSeer reference and obstruction sensor reference be specified. See example configuration files.

uuid_base - Generally speaking, you no longer need to specify this parameter for Accessories. The plugin will now automatically set it to the string "Ref" + the device reference number. The only time you need to manually set it is if you use the same HomeSeer reference for two or more Accessories (It is possible you could use the same HomeSeer reference number to, e.g., make a lock appear as both a lock and a switch, but other than these odd types of use cases, this should virtually never happen). You should continue to specify uuid_base for Events.

## F.2. Platform options
(Further clarification of this section is needed.)

```
"platform": "HomeSeer",             // Required
"name": "HomeSeer",                 // Required
"host": "http://yourserver",        // Required - If your HomeSeer setup requires username / password authentication, use "http://user:password@ip_address:port"
"poll" : 10                         // Optional - Default polling rate in seconds to check for changed device status
"ASCIIPort":11000                   // Optional - Defaults to 11000. This is the TCP/IP Port for ASCII control interface. Used for Instant Status. Must match setting on "Tools" -> "Setup" -> "Network" tab of HomeSeer.
```

## F.3. You may need to include Username / Password

If you have HomeSeer set up (i) on a different subnet, or (ii) you've un-checked the "No Password Required for Local/Same Network Login"  box on HomeSeer's Tools -> Setup -> Network page, you will need to include your user name and password in your "host" definition. The format is as follows:

`````
"host": "http://user:password@yourserver"
`````


## F.4. All Accessories options

```
"ref":8,                            // Required - HomeSeer Device Reference (displayed on the HS Device Advanced Tab)
"type":"Lightbulb",                 // Required - Identifies a supported device type. Case sensitive!
"name":"My Light",                  // Optional - HomeSeer device name is the default
"uuid_base":"SomeUniqueId2"         // Optional - For accessories, Defaults to the string "Ref" plus the HomeSeer Device Reference added on (e.g., "REF235"). Specify it for events. Must be unique!
```

# G. Notes on Specific Device Types

## G.1 - All / General Notes

## G.2 - Lightbulbs Group

Since lightbulbs are one of the most common accessories, the plugin has been updated to make it easier to specify lightbulb accessories. You no longer need to individually specify each as an accessory. Instead, you can specify the HomeSeer references for lightbulbs (both dimmable and binary-switched) as a group using the lightbulb group entry identifyer "lightbulbs" in your config.json file like so:
    
    			"lightbulbs": [308, 311, 314, 317, 400, 415],
          
Note that you * must * use square brackets. 

Use of the "lightbulbs" entry is optional and you can, instead, continue to specify bulbs individually in config.json. See the sample configuration files in the "config" folder for an example of how the "lightbulbs" entry is specified. This may not work reliably for non-Z-Wave devices as it relies on the  presence of the string "Z-Wave Switch Binary" or "Z-Wave Switch Multilevel" in the HomeSeer device data to determine whether the bulb is dimmable or not. If you include a non-Z-Wave binary switch in this array, it will default to dimmable even if it is a binary switch! The solution to this is to simply specify non-Z-Wave bulbs as part of the "accessories" array

## G.3 Garage Door Openers

Support for Garage Door Openers has returned. To add a garage door opener, put a GarageDoorOpener entry in the accessories section of your config.json file along the lines of:

{"type":"GarageDoorOpener", "name":"myGarageDoor", "ref":648, "obstructionRef":649 },

where "ref": identifies the reference number of the HomeSeer device that controls the opening / closing of the garage door. This may be designated "Roll Up Door" in Homeseer, and
where "obstructionRef": identifies the obstruction sensor. This may be designated as "Barrier Sensor" in HomeSeer.

This has been tested with the GoControl/Liner GD00Z-4 garage door opener. I believe it will also work with the Aeotec garage door opener. If you have another Z-Wave opener and can't get that to work, please let me know in the "issues" section. Note that hte "Barrier Sensor" in the GoControl/Linear/Aeotec devices has an odd implementation - sometimes, its used to report whether the barrier (garage door) is obstructed, but at times it reports a "special" value (74) indicating its battery is low. The plugin doesn't distinguish between a battery warning or a true obsruction so if you see an alert (!) symbol  displayed on the HomeKit device icon, you should check on HomeSeer to determine if this is a battery issue or something else. Also, the fact that an obstruction is indicated in the iPhone Home act doesn't actually affect operation - your "real" door opener is what actually decides whether the door can be moved.

## G.4 Window Coverings



See [index.js](https://raw.githubusercontent.com/jrhubott/homebridge-homeseer/master/index.js) for full configuration information or [config.js](https://raw.githubusercontent.com/jrhubott/homebridge-homeseer/master/config/config.json) for sample configuration


