## Important! This was our initial solution, but we changed it because home-assistant already has an integrated solution for this, see [Raspberry PI GPIO Binary Sensor](https://github.com/rener2/BuildIT/wiki/Reading-from--root-.homeassistant-folder-with-PHP) (implemented in our configuration.yaml file)

Example code:  
"""  
Example code uses pin number 4.  
returns: "1" if there is movement, "0" if there is no movement.  
Note: PIR sensor goes to state "1" pretty fast, but takes 3-8 seconds to go back to "0".  
"""
```Python
 #!/usr/bin/python   
 #!/root   
 import time  
 import sys  
 import RPi.GPIO as GPIO  
 GPIO.setmode(GPIO.BCM)  
 GPIO.setwarnings(False)  
 GPIO.setup(4, GPIO.IN)   
 print(GPIO.input(4))
```  
