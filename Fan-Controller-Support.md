# HomeSeer Fan Controller Support 

This page is a work-in-progress.

This advice is based on comments from other users and I have not tested further:

To get the HomeSeer fan controller (HS-FC200) to work properly, you need to alter the "Status Graphics" page for the fan device to what is shown at the following links:

** Note, there may be a small issue in this -- It shows "On" as being set to 100, but I think maybe that needs to be 99, and level 3 should be 98.

<img src="https://github.com/jvmahon/homebridge-homeseer/blob/master/docs/Fan/Status_Values.png" >


<img src="https://github.com/jvmahon/homebridge-homeseer/blob/master/docs/Fan/Status_Graphics.png" >

