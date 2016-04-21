Put startup.sh (shell script into the root and make it execute on startup). Startup.sh fires up RFID sensor ("katse.py"), rewriteConfiguration.py that copies the other conifguration.yaml from the php page location and finally, it starts the home-assistant itself.  

If you want to start home-assistant by hand in linux terminal, you have to type "sudo hass --open-ui"