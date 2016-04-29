Put startup.sh shell script into the /root folder and make it execute on startup(google on how-to, we didn't do it ourselves). [Startup.sh](https://github.com/rener2/BuildIT/blob/master/startup.sh) fires up RFID sensor ("katse.py"), rewriteConfiguration.py that copies the other conifguration.yaml from the php page location and finally, it starts the home-assistant itself.  

As you can see from the startup script, katse.py, rewriteConfiguration.py are located in the /root/.home-assistant folder.  
  
If you want to start home-assistant by hand in linux terminal, you have to type "sudo hass --open-ui"