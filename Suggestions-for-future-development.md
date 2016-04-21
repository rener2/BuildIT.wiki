1)Make improvements in the PHP page (suggestions are listed on the php page beginning comments). Also add a button to restart home-assistant.  
  
2)Make a custom_raspberry_switch sensor instead of using a bunch of command line sensors and a bunch of python scripts (on/off switches essentially do the same thing - turn a GPIO pin HIGH or LOW). Use raspberry binary sensor as an example (lines 48-57 in the configuration.yaml file).    
  
3)The RFID and temperature automation doesn't work. Watch the triggers in the buildit.sql database and try to figure out why doesn't it work. When you figure out why, you need to change existing database on the raspberry (or update trigger table).  
  
4)We noticed a bug where home assistant suddenly stops working. We suspect that it is caused by another home-assistant instance starting before closing the old one.  
  
5)Move the project from /root/.homeassistant/ to home/.homeassistant/ so you can write configuration.yaml straight from the PHP file without using python script for that(we had some superuser permission issues)