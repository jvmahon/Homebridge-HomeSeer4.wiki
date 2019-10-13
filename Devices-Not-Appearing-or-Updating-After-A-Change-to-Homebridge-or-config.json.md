After an update to homebridge or if "too many" changes re made to config.json, you can sometimes get into a situation where the iOS Home Application either no longer recognizes a previously paired homebridge, or else it can't "see" homebridge for pairing.

The only way I've found to solve this is to do the following:

1. first delete the homebridge bridge from your iOS home application. This, unfortunately, has the effect of deleting all of the devices on that bridge from the iOS Home application.

2. You'll now want to re-pair iOS and Homebridge. However, if homebridge previously successfully paired, it won't pair again! To fix that, you need to delete the contents of two folders, "persist" and "accessories".  The "persist" and "accessories" folders are located in the same folder as your config.json file.

3. Delete the contents of the "persist" and "accessories" folder and then re-start homebridge.

     * In windows, these folders are typically located at the path:  C:\Users\[your user name]\.homebridge

     * In Linux, these folders are typically located at the path: /home/pi/.homebridge
For Linux you may need to change the mode of the folders to 777 and delete using the following:

`````
     sudo chmod -R 777 /home/pi/.homebridge/persist
     sudo chomod -R 777 /home/pi/.homebridge/accessories
     rm -r /home/pi/.homebridge/persist
     rm -r /home/pi/.homebridge/accessories
`````

4. After homebridge re-starts, then re-pair with the iOS Home applicatin.

