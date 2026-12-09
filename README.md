Based on the great work over at \
https://github.com/ccutrer/balboa_worldwide_app/wiki
https://github.com/ccutrer/balboa_worldwide_app/blob/master/doc/protocol.md


# esp8266_spa
Control for a Balboa spa controller using the esp8266 (tested on BP2100 and BP601 series)

The sketch connects to the tub, gets an ID and spits out the state to the MQTT broker on topics "Spa/#".
You can control the tub using the subscribed topics, f.e. "Spa/light" with message "ON" for maximum compatability with openhab.

Maybe you need to adjust the sketch to your tub configuration (number of pumps, connection of blower, nr of lights...). You may find the DEBUG comments useful for this task.

Bonus: you may add several relays or such like I did ;-)

# Getting started
- Make sure your Spa is using a Balboa controller
- This is known to work on and developed on a BP2100G0 and BP601 series controllers. Yours may be compatible.
- Get the parts
- Flash the esp8266 fom the Arduino IDE or PlatformIO
- Connect everything together
- Hook up on the Spa
- Enjoy and get tubbin' ;-)

# Initial Research
- Verify you have the wifi port or another port to the Balboa spa controller. This should be the same port as the touch screen. In my case I had a open port on the spa controller board and another daisy chain off the touch screen.

- Verify compatability and voltages before getting your parts so you are not stuck getting another trasceiver that is 3.3 (anyone have any uses for 5V RS485?)

- I was able to find the port on the spa controller by using the referce chart on the inside of the spa controller panel. 

Example Spa Controller diagram (should be on the back of your controller cover)
![SpaPanelRef](./images/58-138-3252(6-SCHEMATIC)_XL__23431.jpg)

## Testing ATX Micro Voltage

- To test the voltage on the WIFI Transceiver (J34 or J35 from the image above) I had a ATX Molex Micro to ATX Molex Micro for this project. The plan was to cut the cable and have two ATX Molex Micro adapters incase one breaks. This adapter worked perfectly to help me pin out the voltages.

- When testing the pins from the ATX Molex Micro I could see 15.67V on two of the pins. Keeping my ground pin I was seeing 1.5V or so on the RS485 lines.

![Voltage](./images/Voltage_Multimeter.jpg)
![Multimeter](./images/Voltage_Pins.jpg)

## ATX Molex Micro Pinout 
This is a rough sketch of the pins from my Spa Controller. Make sure you test and make a similar pinout so you remeber which ones to solder up when it comes to wiring.

| Pin | Value |
| --- | ----- |
| 1   | RS485 |
| 2   | GND   |
| 3   | 15V   |
| 4   | RS485 |

![PinOut](./images/PinOut_ATXMolexMicro_Balboa.png)



# Parts
- Get a esp8266, perferable a Wemos D1 Pro in case you need to attach a seperate antenna. ESP32 should also work just need some different libaries.
- RS485 bus transceiver, (for example the "ARCELI TTL To RS485 Adapter 485 Serial Port UART Level Converter Module 3.3V 5V")
![RS485Link](https://www.amazon.com/dp/B0H28WMNRS?ref=ppx_yo2ov_dt_b_fed_asin_title)
- A DC-DC converter for powering from the Tub (LM2596 for example)
- breadboard, wire etc...
***NOTE: Make sure to get a 3.3V RS485. The older MAX485 tranceivers are 5V***


# Hardware connections
![Example](https://github.com/EmmanuelLM/esp8266_spa/blob/master/esp8266_spa_bb.png)
- Look up finding the right wires on https://github.com/ccutrer/balboa_worldwide_app/wiki#physical-layer
- Connect the DC-DC converter to the supply wires (+ and Ground) from the Tub
- Set the DC-DC converter to output 3.3V. This output voltage (+ Ground) should then connect to the Wemos D1 Mini Pro and the RS485 transceiver
- Connect the RS485 transceiver to the A and B wires
- Connect the esp8266-TX to the RS485 TX
- Connect the esp8266-RX to the RS485 RX

![Example](./images/PXL_20210101_104120166.jpg)

# Debug
- First, check your voltages - the system is running at 3.3V
- The RX (and to some extent the TX) LEDs of the RS485 transceiver (if using the one above) should light up as data goes through. If that is the case you know data is being converted from RS485 to TTL
- The Wemos D1 Mini Pro should spit out data to the MQTT broker (MQTT Spy can be useful here to see: 1. that it is connected to the wifi; 2. that it is connected to the broker). If that is the case, you know the device can communicate over MQTT
- Swap A and B - in my personal experience, if A & B are the wrong way round, the hot tub display (if you have one) will display (NO COMM) as the RS485 traffic get garbled by the esp8266_spa
- Verify the RS485 Transceiver supports 3V (needed for Spa controller)

# Appetiser using OpenHab...
![Example](./images/spa_openhab.png)

# HomeAssistant integration
The system uses HomeAssistant autodiscover and should just appear in the MQTT Integration under "Esp Spa"
![Example](./images/Hassio.png)

# Software Setup
This assumes you have already installed Arduino IDE, a Home Assistant server or some MQTT server set up. We need to be able to send the messages somewhere on the network.

It is recommened to build and test the software before wiring up the hardware. The ESP8266 uses the RX and TX pins for UART to the RS485. When it is wired up you cannot flash firmware over USB. It is best to get the wireless upload tested and verified before attaching the RS485 transceiver. 

## D1 mini Pro setup
In the Arduino IDE add the Additional board manager URL: http://arduino.esp8266.com/stable/package_esp8266com_index.json

To add a Additional board manager URL click File->Preferences and paste at the bottom of this window.

![AdditionalBoardManager](./images/ArduinoAdditionalBoards.jpg)

Add the libraries needed:
- Arduinojson
- CicularBuffer
- PubSubClient

![ArduinoLibraryManager](./images/LibraryManager.jpg)

## Software Changes Required
- Change the WIFI_SSID string to match your network SSID.
- Change the WIFI_Password string to match your network password.
- Chnage the BROKER IP string to your local MQTT server IP
- Change the BROKER_LOGIN and BROKER_PASS to your Home Assistant Login or MQTT server login.
- Update the TZ_INFO to your timezone if you want to have the Time Sync Enabled

## Connecting board
Connect the ESP8266 to a USB port on your computer compiling the Arduino Sketch. If using the D1 mini Pro select it from the drop down and Verify the sketch. Once the software is built upload to the D1 mini pro.

## Verify Connection
Verify you can see the D1 mini pro on the network. I was able to log in to my network admin tool and see a new device and the IP address assigned to it verifying the SSID and network password was successful. 

## Checking MQTT
To test MQTT message download a program to help sniff the MQTT traffic. On my Android phone I used MyMQTT. This allowed me to input the IP address, username, and password to connect to the MQTT server. Then supscribe to Spa/# to get all the relevent spa information. Even without communicating with the Spa we will see connection information in the MQTT server. This can help us verify the Arduino OTA. 

## Pushing Binaries
To update and send new binaries to the device we have a few options that will bypass the RX and TX lines that will be used for the RS485 and prevent USB comunication.

### Arduino OTA
From the Arduino IDE you can send new firmware to the connected device if you have the

```c++
#define ENABLE_ARDUINO_OTA true
```

Test the OTA with connecting the D1 mini pro to a wall for power and uploading some software. In the MQTT logs you should see ```Spa/node/debug Update started ```

### Pushing Binary Package to IP
Find the IP address of your device once it is connected to your network. In a web browser navigate to:

```http://[deviceip]/update```

Example:
http://192.168.1.1/update

You will be presented with a basic webpage that allows you to upload a binary package to the D1 mini pro.
![webpagescreenshot](./images/firmwareUpdate.jpg)

This binary image is built from the Arduino IDE. The .bin will be in the same location as your sketch and can be slected and uploaded to the D1 mini pro.

![BinaryExport](./images/ExportBinary.jpg)

When uupdating the firmware you should see logs in the MQTT server
```Spa/node/debug Update started ```

# Finished product
![finishedProduct](./images/Final_Build.jpg)

# TODO
- Add more documentation
- Add fault reporting
- Add more setting possibilities (filter cycles, preferences maybe)
