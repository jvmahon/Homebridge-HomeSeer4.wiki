
# Running Mulitple Instances of HomeBridge
This is a stub entry explaining how to run multiple instances of homebridge at once. Additional edits for clarity would be appreciated.

In some cases, a user may want to simultaneously run more than on instance of homebridge and the HomeSeer plugin. Reasons for this can include:
* You will need to run multiple instances if you have more than 100 accessories to be bridged
* You may be able to obtain better performance using multiple instances as it increases parallelism. I generally like to have no more than 50 or so devices per instance and run 2 instances.
* You may obtain better performance using multiple instances if you need to support different homebridge "platforms" and some of them can be blocking or respond slowly. For example, the Thermostat plugin that I use communicates over the Internet and tends to block other homekit accessories while it does so and for that reason, I've set it in its own instance so it doesn't block the HomeSeer plugin.


## How To Run Multiple Instances of homebridge and its Plugins

1. Divide your config.json file into two or more files each named config.json 

1. Each of the resulting config.json files should contain less than 100 accessories entries. 

1. Be  sure that you change the homebridge "username" and port number in each config.json file so they do not match. For example, use port 51828 in the first config.json and port 51829in the second. Similarly, you could use usernames like "CD:22:3D:E3:CE:30" in the first config.json and "CD:22:3D:E3:CE:31" in the second.

1. Create two directories in which to place the parts of your config.json. As an example on Linux, I use the two directories /var/homebridge/instance1 and /var/homebridge/instance2.  On Windows, I similarly use: C:\Users\[my user name]\homebridge\instance1 and C:\Users\[my user name]\homebridge\instance2

1. On Linux, make sure the two directories have full rwx permissions. 

1. Start the homebridge instances separately, using the -U option to specify the directory in which you placed the config.json files. For example, in Linux, execute:

````
     homebridge -U /var/homebridge/instance1

     homebridge -U /var/homebridge/instance2
````

Similarly, in windows:
````
     homebridge -U "C:\Users\[my user name]\homebridge\instance1"

     homebridge -U "C:\Users\[my user name]\homebridge\instance2"
````
Note that the quotes around the directory names will be needed if the directory names contain spaces.


This will then create two bridges, each of which can have up to 100 accessories. You'll have to add each bridge as a separate pairings to the Home app, but once that's done, you're all set.