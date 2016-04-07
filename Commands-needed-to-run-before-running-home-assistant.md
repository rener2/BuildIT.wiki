### Run these commands before running "hass --open-ui" to create home-assistant files under "/root/.homeassistant/", but not "/home/pi/.homeassistant". Secondly these commands are needed to run in order to run the python scripts from the right folder (creates some errors in our project if you dont).
sudo -i  
cd /root/.homeassistant  
hass --open-ui