#Enabling i2c in raspberry:  
https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c  
  
#Guide to getting light resistor to work with raspberry
https://www.youtube.com/watch?v=m5JwOWYmLK8

No ADC, can't test yet.
Using this to detect if it's dark/light/dim.

http://www.instructables.com/id/Raspberry-Pi-I2C-Python/step5/Example-1-CMPS03-Compass-Module/

sudo apt-get install i2c-tools. If this fails, try running sudo apt-get update

sudo apt-get install python-smbus

sudo adduser pi i2c.
Now run sudo reboot to reboot, and test the new software.

To test the software, run the command i2cdetect -y 0 or i2cdetect -y 1

now if something is connected it should return some kind of a value in the matrix and 
then u can see the address of the module (for example 0x50)

#Troubleshoot "could not open file /dev/i2c-0 or /dev/i2c/0":    
https://www.raspberrypi.org/forums/viewtopic.php?t=74763&p=535672