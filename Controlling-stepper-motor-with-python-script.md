https://learn.adafruit.com/adafruits-raspberry-pi-lesson-10-stepper-motors/overview

didn't work, got to look it over

http://www.eeweb.com/project/mohd_kashif/controlling-of-stepper-motors-using-raspberry-pi

New codes (BuildIT/stepper_door_open.py, BuildIT/stepper_door_close.py, BuildIT/stepper_curtain_open.py, BuildIT/stepper_curtain_close.py) work but stepper motor default enable mode is 0, which means, that the stepper motor starts turning as soon as it gets power, the problem can be solved by setting stepper motor pin output value to 1 before the stepper motor gets power.  

This can be done for example with a python startup script, or simply setting the stepper motor enable pin output value to 0 before stepper motor is connected to power.  

We did not need to do this because the enable mode value changed during testing. (for some odd reason)