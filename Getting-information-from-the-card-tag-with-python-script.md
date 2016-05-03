#### Getting information from the USB port with python script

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

#### Getting information from the card/tag with python script

To get the information from the card/tag we need to create a new Python script called katse.py.  Script katse.py writes the data to the tag.txt fail when the card/tag is swiped over the RFID reader. The card/tag data stays in the tag.txt fail 10 seconds before the data will be erased from the fail.  
**Important!** We need to import _Simple_reader_ and _time_.

    import Simple_reader as rdr
    import time


    def authentication():
  
	choice=0

	while True:
		choice=rdr.tagRead()
		f=open("tag.txt", "w")
		f.write(choice)
		f.close()
                time.sleep(10)
		f=open("tag.txt", "w")
		f.close()                
		authentication()

    if __name__ == "__main__":

	authentication()








