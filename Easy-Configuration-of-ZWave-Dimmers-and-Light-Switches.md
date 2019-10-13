# Lightbulbs

Since Z-Wave lightbulbs are one of the most common accessories, the plugin has been updated to make it easier to specify lightbulb accessories. You no longer need to individually specify each as an accessory (though that remains as an option). Instead, you can specify the HomeSeer references for lightbulbs (both dimmable and binary-switched) as a group using the lightbulb group entry identifier "lightbulbs" in your config.json file like so:
    
    			"lightbulbs": [308, 311, 314, 317, 400, 415],
          
Note that you * must * use square brackets to surround the HomeSeer device reference numbers. 

Use of the "lightbulbs" entry is optional and you can, instead, continue to specify bulbs individually in config.json. See the sample configuration files in the "config" folder for an example of how the "lightbulbs" entry is specified. This may not work reliably for non-Z-Wave devices as it relies on the  presence of the string "Z-Wave Switch Binary" or "Z-Wave Switch Multilevel" in the HomeSeer device data to determine whether the bulb is dimmable or not. If you include a non-Z-Wave binary switch in this array, it will default to dimmable even if it is a binary switch! The solution to this is to simply specify non-Z-Wave bulbs as part of the "accessories" array