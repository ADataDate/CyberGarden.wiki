Welcome to the CyberGarden wiki!

# Custom Cyber Garden MakeCode Extension - https://github.com/ADataDate/pxt-cybergarden

## Micro:bit 1 - https://makecode.microbit.org/_9EYM7E08KWyA
* CCS811 Air Quality Sensor ("TVOCs", "eCO2")
* BME280 Environmental Sensor ("Humidity", "Pressure", "Temperature")
* ALS-PT19 Analog Light Sensor ("Light")
* Soil Moisture Sensor (SoilMoisture1)
* Distance Sensor ("Distance")
* Neopixel LEDs

## Micro:bit 2 - https://makecode.microbit.org/_29sU22DCm5pJ
* Soil Moisture Sensor ("SoilMoisture2")
* Microphone 
* Spectrum Analyzer 
* Neopixel LEDs (Connected to Fiber Optics)

## Micro:bit 3 - https://makecode.microbit.org/_7TJVtzLhbAwd
* Soil Moisture Sensor ("SoilMoisture3")
* Soil Moisture Sensor ("SoilMoisture4")

## Micro:bit 4 - https://makecode.microbit.org/_HUx3xkh3sPYc
* Soil Moisture Sensor ("SoilMoisture5")
* Pulse Sensor ("HeartBeat")
* Neopixel LEDs

## Micro:bit 5 - https://makecode.microbit.org/_7V10qbRDqRvT
* Receiver 




### Python script to read serial data from the receiver micro:bit connected to the Raspberry Pi 3. Running this script on the raspberry pi will print each serial message received from each micro:bit sender connected to the micro:bit receiver. There are four total micro:bit senders. The data they each send is listed above. 

import serial  
serialport = serial.Serial("/dev/ttyACM0", 115200, timout=0.5)  


while 1:  
&nbsp;&nbsp;&nbsp;&nbsp; items = serialport.readlines()  
&nbsp;&nbsp;&nbsp;&nbsp; for item in items:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; decoded = item.decode("utf-8")  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; string = decoded.split()  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; if len(string):  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; print(string[0])  

To put the formatted serial data into a CSV file use the following script:  
