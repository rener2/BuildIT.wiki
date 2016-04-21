An example of using Raspberry PI GPIO ```binary_sensor``` in home assistant.
Additional reading: https://home-assistant.io/components/binary_sensor.rpi_gpio/
To add sensor, you first need to add following to your code:
```YAML  
binary_sensor 1:                     #Random name    
  platform: rpi_gpio                 #Required, platform must be rpi_gpio!     
  name: PIR_LIVING_ROOM              #Random name    
  ports:                             #ports = GPIO pins on Raspberry     
    4: pir_living_room               #number_of_pin: random_name      
  pull_mode: "UP"                    #default, not required to add to code. Don't exactly understand it.    
  bouncetime: 50                     #default, not required to add to code. Don't exactly understand it.    
  invert_logic: false                #default, not required. If you want to invert the result, change to 'true'.    
```
Example use of Raspberry Binary sensor in configuration.yaml code.  
```YAML  
binary_sensor 1:                    #Previously explained.  
  platform: rpi_gpio  
  name: PIR_LIVING_ROOM    
  ports:   
    4: pir_living_room  
  pull_mode: "UP"  
  bouncetime: 50  
  invert_logic: false  
  
switch 1:                            #Switch to turn on the light.   
  platform: command_switch  
  switches:  
    living room led:  
      oncmd: "/root/.homeassistant/light_on.py"  
      offcmd: "/root/.homeassistant/light_off.py"  
  
automation:                                             #https://home-assistant.io/components/automation/                     
- alias: "Turn on LED"  
  trigger:  
    platform: state  
    entity_id: binary_sensor.pir_living_room            #Note that it's binary_sensor. not sensor.  
    # Optional  
    from: 'off'                                         #Binary sensor uses 'off' and 'on' to trigger.  
    to: 'on'  
  action:  
    entity_id: switch.living_room_led  
    service: switch.turn_on  
```

