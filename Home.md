Welcome to the CyberGarden wiki!

# Custom Cyber Garden MakeCode Extension - https://github.com/ADataDate/pxt-cybergarden

## Micro:bit 1 - https://makecode.microbit.org/_5YzEjcbdLXML
* CCS811 Air Quality Sensor ("TVOC", "eCO2")
* BME280 Environmental Sensor ("HUM", "PRES", "TEMP")
* ALS-PT19 Analog Light Sensor ("LIT")
* Soil Moisture Sensor (SM1)
* Distance Sensor ("DIST")
* Neopixel LEDs

## Micro:bit 2 - https://makecode.microbit.org/_29sU22DCm5pJ
* Soil Moisture Sensor ("SM2")
* Microphone ("MIC") 
* Spectrum Analyzer 
* Neopixel LEDs (Connected to Fiber Optics)

## Micro:bit 3 - https://makecode.microbit.org/_7TJVtzLhbAwd
* Soil Moisture Sensor ("SM3")
* Soil Moisture Sensor ("SM4")

## Micro:bit 4 - https://makecode.microbit.org/_HUx3xkh3sPYc
* Soil Moisture Sensor ("SM5")
* Pulse Sensor ("HR")
* GSR Sensor ("GSR")
* Neopixel LEDs

## Micro:bit 5 - https://makecode.microbit.org/_7V10qbRDqRvT
* Receiver 




### Python script to read serial data from the receiver micro:bit connected to the Raspberry Pi 3. Running this script on the raspberry pi will print each serial message received from each micro:bit sender connected to the micro:bit receiver and save the data in a comma-delimited format to a CSV file. There are four total micro:bit senders. The data they each send is listed above. 

import serial  
import csv  

if __name__ == "__main__":  
&nbsp;&nbsp;&nbsp;&nbsp; serialport = serial.Serial("/dev/ttyACM0", 115200, timeout=0.5)  
 
&nbsp;&nbsp;&nbsp;&nbsp;try:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; with open("test.csv", "w") as csvfile:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; sms_write = csv.writer(csvfile, delimiter=",", quoting=csv.QUOTE_NONE)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;while 1:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;items = serialport.readlines()  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;for item in items:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; decoded = item.decode("utf-8")  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; string = decoded.split()  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  if len(string):  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; split_string = string[0].split(":")  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;print(split_string)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sms_write.writerow(split_string)  
&nbsp;&nbsp;&nbsp;&nbsp; except KeyboardInterrupt:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; print("Keyboard interrupt")  
 
