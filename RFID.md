**Hardware used**:  
*     MSP-EXP430G2 launchpad, meant for use with Texas Instruments boosterpacks, as
shown on Figure 1.  

![](https://github.com/rener2/BuildIT/blob/master/images/msp430.jpg)


              Figure 1.

*    DLP7970ABP: TRF7970 RFID/NFC reader as shown on Figure 2.  

![DLP7970](https://github.com/rener2/BuildIT/blob/master/images/DLP7970ABP.jpg)


                                    Figure 2.  


The DLP-7970ABP is an add-on board designed to fit TI’s MCU LaunchPads that incorporates DLP Design’s DLP-RFID2 RFID module. Neither of the two components can operate without the right firmware, so the launchboard will need to be interfaced to know what to do with the information coming from the boosterpack. The MSP430 needs to know which hardware mode it needs to use. This needs to be defined in the hardware by putting the jumpers on top of the launchpad in the correct position. The DLP7970 has a jumper on it, which needs to be put to position 2 for the firmware to work, as shown on Figure 2. Once the launchpad and boosterpack are connected, then the launchpad has a standard micro USB to USB cable with it, which needs to be connected to a Windows PC in order to upload the right firmware onto it. If all is connected correctly, then a green light will turn on on the DLP7970, as shown on Figure 2.

*    **Uploading the firmware to the launchpad**:  
The MSP430 is a multi-purpose launchpad, which is now connected to the DLP7970. For the multifunctional MSP430 to know how to communicate to the boosterpack, it will require the correct firmware. The firmware can be found on the Texas Instruments web page. A windows PC is required to upload the firmware since the flashing process uses a program called UniFlash (Windows) to upload the firmware to the MSP430.  

*    **Launchpad Firmware**:  
Once the correct firmware has been uploaded to the launchboard, it will begin transmitting
RFID information to the virtualCOM port it is connected to if any ISO 15693, 14443 A or B
RFID tags are present in the reader’s field. Any terminal can connect to the Boosterpack. The
only thing that needs to be made sure, is that the following settings are correct:
*    Send/receive on the correct communication channel
*    Baud Rate: 9600
*    Parity: None
*    Data Bits: 8
*    Stop Bits: 1
*    Flow control: Hardware  

Once the launchboard and boosterpack are ready, they may be connected to one of the
Raspberry Pi’s USB ports.  
  
The firmware defines how the two components will work as one. The DLP7970 is connected to the MSP430 launchpad using SPI(serial), using a hardware Universal serial communication interface(USCI). The launchpad is the master device and initiates all communication with the reader. The anti-collision prodedures (as described in the ISO standards 14443A/B and 15693) are implemented in the microcontroller firmware to help the reader detect and communicate with one proximity integrated circuit card (PICC) or vicinity integrated circuit card (VICC) among several PICCs/VICCs.
The information it will be sending in the case of one ISO 14443 type A tag, will be a tag on one line and the number of tags found on the other. The tag information sent by the reader will be kept in a cache, which only empties when the reader transmits information.



