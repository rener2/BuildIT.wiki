We connect the reader to the Pi and see which USB port it is sending its data to. In the
case of the Raspberry it is /dev/ttyACM0 in the Raspbian operating system. 

To get the information from the USB port, a new Python script needs to be created. Firstly,
the serial library needs to be downloaded and installed via the terminal for using the serial
interface on the Raspberry.
Next we created a python module, called Simple_reader.py. The module consists of 1 function,
which tries to read a tag. If it gets an error, an exception is given and the module returns a 0.
The function uses the readline() function for reading the com-port.
An infinite loop scans for the tags but does not return a value right away. The loop has an “if”
statement which searches for the fifth cycle in the loop and for the line in the com port to
contain “ISO”. If the condition is met, then the text around the tag is discarded and only the
tag ID is returned, as shown below:


    import serial

    def tagRead():
    import serial
    try:
        serial= serial.Serial("/dev/ttyACM0", baudrate=9600)
        n=0
        serial.flushInput()
        serial.flushOutput()
        while True:
        	data=serial.readline()
                n=n+1
                if data[0:3]=="ISO" and n>3:
                    myString1=data.find('[')+1
                    myString2=data.find(',')
                    serial.flush()
                    serial.close()
                    return data[myString1:myString2]
    except Exception as e:
        return 0  










