When running home assistant sensor, like this one (code from the Configuration.yaml):  
```python  
sensor 1:  
  platform: command_sensor_custom  
  scan_interval: 1  
  name: "light_sensor"  
  command: "/root/.homeassistant/light_sensor.py"  
```  
  
You may encounter "No such file or directory" exception.  
#Solution 1:  
In order to prevent this, make sure you have:  
1) a shebang line on the first line of the pyhthon script  
2) you have made python script executable  
  
#Solution 2: 
Add "python" in front of the command. NOTE! This makes the script run from the directory you ran homeassistant, so it is advised to rune the "hass --open-ui" command from the .homeassistant folder!!  
Your sensor should now look like this: 
```YAML
sensor 1:  
  platform: command_sensor_custom  
  scan_interval: 1  
  name: "light_sensor"  
  command: "python /root/.homeassistant/light_sensor.py" 
```
