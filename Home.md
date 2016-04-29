### IMPORTANT!  
You have to change the hyperlink to the configuration page seperately on every house, read [How to change configuration page address](https://github.com/rener2/BuildIT/wiki/How-to-change-configuration-page-address).  
  
### Welcome to the BuildIT project documentation!  

This wiki contains guides and very useful links that were used to make this project a reality.  

In addition, this wiki contains solutions for the most likely errors and problems that a developer faces when working with the project.    
### Images  
![alt tag](https://raw.githubusercontent.com/rener2/BuildIT/master/images/front-end.png)  
![alt tag](https://raw.githubusercontent.com/rener2/BuildIT/master/images/Configuration_page.png) 
![alt tag](https://raw.githubusercontent.com/rener2/BuildIT/master/images/House.jpg)  
  
## Documentation  
### Logic diagrams  
[Command sensors](https://raw.githubusercontent.com/rener2/BuildIT/master/Logic%20diagrams/Command_sensor%20logic.png) - diagram that shows how home-assistant gets data from custom sensors (command_line functions or programs ran by command_line)(used for PIRs, DHT22)   
[RFID](https://raw.githubusercontent.com/rener2/BuildIT/master/Logic%20diagrams/RFID%20logic.png) - diagram that explains how the RFID input gets read into the home-assistant interface.  
[Configuration page and configuration(.yaml)](https://raw.githubusercontent.com/rener2/BuildIT/master/Logic%20diagrams/Software_logic.png) - This diagram explains how data gets from the configuration page (written in PHP) into home-assistant and its configuration file.    
[Command switch](https://raw.githubusercontent.com/rener2/BuildIT/master/Logic%20diagrams/command_switch%20logic.png) - this diagram shows how command switch works. (used for LEDs/fan/doors/curtains)
### Controlling elements and sensors   
[AM2302 (wired DHT22) with RaspberryPi](https://github.com/rener2/BuildIT/wiki/AM2302-(wired-DHT22)-with-RaspberryPi)  
[Controlling fan with raspberry](https://github.com/rener2/BuildIT/wiki/Controlling-fan-with-raspberry)  
[Controlling LED through Raspberry pi's pins](https://github.com/rener2/BuildIT/wiki/Controlling-LED-through-Raspberry-pi's-pins)  
[Controlling stepper motor with python script](https://github.com/rener2/BuildIT/wiki/Controlling-stepper-motor-with-python-script)  
[Light resistor sensor](https://github.com/rener2/BuildIT/wiki/Light-dependent-resistor-sensor)  
[Getting readings from PIR with home-assistant](https://github.com/rener2/BuildIT/wiki/Raspberry-PI-GPIO-Binary-Sensor)  
[Reading PIR value with python script](https://github.com/rener2/BuildIT/wiki/Reading-PIR-value-with-python-script)  
### Hardware
[Wiring of the houses](https://drive.google.com/open?id=0B0zKg-MYr1U9Uzhpa05IbFVKZzQ)  
[Prices of the components](https://drive.google.com/open?id=1XMlVD2X9gtD8igqb-xLwiSoYy7ZVc_uSk15ZG9G7nBc)
  
### Home-assistant  
[Starting home assistant](https://github.com/rener2/BuildIT/wiki/Starting-home-assistant)   
[Difference between trigger and condition](https://github.com/rener2/BuildIT/wiki/Difference-between-trigger-and-condition)   
[Homepage (frontend.html) location](https://github.com/rener2/BuildIT/wiki/frontend.html-location)  
[Homeassistant configuration(.yaml) location](https://github.com/rener2/BuildIT/wiki/Homeassistant-configuration-location)  
[Homeassistant source location](https://github.com/rener2/BuildIT/wiki/Homeassistant-source-location)  
### Raspberry pi  
[Accessing Pi as Super User from WinSCP](https://github.com/rener2/BuildIT/wiki/Accessing-Pi-as-Super-User-from-WinSCP) 
[Mysql and php to raspberry](https://github.com/rener2/BuildIT/wiki/Mysql-and-php-to-raspberry)  
[Reading from root .homeassistant folder with PHP](https://github.com/rener2/BuildIT/wiki/Reading-from--root-.homeassistant-folder-with-PHP)  
  
## Troubleshooting  
["No such file or directory"](https://github.com/rener2/BuildIT/wiki/%22No-such-file-or-directory%22)  
[xampp call to undefined function mysql_connect() solution](https://github.com/rener2/BuildIT/wiki/xampp-call-to-undefined-function-mysql_connect()-solution)  
["could not open file /dev/i2c-0 or /dev/i2c/0"](https://github.com/rener2/BuildIT/wiki/Light-dependent-resistor-sensor) 
  
## Suggestions for future development  
Definitely take a look at [suggestions for future development](https://github.com/rener2/BuildIT/wiki/Suggestions-for-future-development)
  
  
 