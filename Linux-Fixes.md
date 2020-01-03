1. Update nodejs
`````
sudo npm install npm@latest -g
sudo npm cache clean -f
sudo npm install -g
sudo n stable
`````
2. Fix path of homebridge.service
`````
(/usr/local/bin/homebridge)
`````

3. Restart homebridge
`````
systemctl start homebridge
`````

4. Update config.json to add the "login" and "password" feilds
`````
"platform": "HomeSeer",
"name": "HomeSeer",
"host": "http://<MY HS SERVER IP>:80",
"ASCIIport":11000,
"login":"<MY USERNAME>",
"password":"<MYPASSWORD>",
`````

5. Uninstall homebridge-homeseer-plugin-2018 plugin if you were using that.

6. Install the homebridge-homeseer4 plugin 

7. Restart the homebridge plugin 