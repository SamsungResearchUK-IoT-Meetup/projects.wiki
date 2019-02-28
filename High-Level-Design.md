# Sensor Farm High Level Design (HLD)

This is the HLD for the Sensor Farm project to fit a number of open source sensors to capture data within the SRUK building. The project is being undertaken by the IoT Meetup Group as a way to expand our knowledge and have fun building and experimenting with prototype IoT devices.

## Introduction and Overview
The Sensor Farm Project seek to create a low cost, open source sensor framework which will inter-work with a gateway to allow data acquisition and data storage of sensor information. This HLD gives a high level view of the major components to be used, and the sub components (i.e. sensor on the sensor board).
Major software components will also be described. The features and functions for those components will be defined at a high level, with details to be given in any sub project folder.

The idea is to create a sensor ‘farm’ or ‘network’ in the SRUK premises that could collect data from around the building. This could then be analysed by the AI and ML teams. The ‘farm’ would use technology developed and demo'd by the OSG team in 2018 to gather data on a data privacy design started by the [Mozilla Web of Things Gateway](https://iot.mozilla.org/gateway/).


## Gateway Device

The [Gateway Device](https://iot.mozilla.org/gateway/) is running on a Raspberry Pi 3B+. Current source code for the [gateway is here](https://github.com/mozilla-iot/gateway/blob/master/README.md). Features of this gateway above what is already provided out the box are:
* A UI element for our platform sensor TODO
* A data capture feature to pull data from a sensor and store in a database.
* A new data schema using WoT protocol. 
* A configuration function to allow configuration of the sensor network.

## Microcontrollers For Sensor Platform

The idea is to put a sensor platform in each meeting room to gather temperature, humidity, light levels, noise, PIR and radar for movement. The platform is to be done cheaply and easily so it could be used as a way to harvest data.

For the first prototype a range of OS sensors have been tested with a Raspberry Pi Zero. Volume of data is made as low as possible since this might be deployed on a WiFi network which is already congested. The demo board will have:
* Heat/Temperature -DHT22
* Moisture - BMP 280
* Light levels (lux) - BH1750
* Noise levels (dB) - LMV324
* PIR (digital) - SR501
* Radar (digital) - RCWL-0516
* OLED (Display) - SSD1306


### Raspberry Pi

### ESP Espressif

### MicroPython

### Espruino


## DataBase

## Services

### Configuration
The device will be configured via a mobile device using a BLE interface. TODO - Details of how this works
For configuration the team are taking the Samsung Bluetooth WiFi Manager as a base. This is a Progressive Web Application (PWA) and will be part of the thingsdemo.samsunginter.net portal. Code for this is [detailed here](https://github.com/SamsungInternet/SamsungBluetoothWiFiManager).


### Onboarding
TODO - Details of how this works

### Data Acquisition
Since this may be a design that gets used for other projects, bigger building and even a basis for massive sensor farms in the future the team opted for simple protocols, but attempt to make the data contained within as conservative as possible.
There are 6 sensors producing data. Ultimately the data will be pushed to a DB and sent on for data analytics and data processing. Hence although important, the data across WiFi will be sent in verbose JSON format (discussed later) and stored on an SQL DB.  From a storage perspective the following estimates have been created:


| Type         | bytes | Units      |
| ------------ | ----- | ---------- |
| Temperature  | 2     | centigrade |
| Humidity     | 2     | g/m3       |
| Light        | 2     | lux        |
| Noise        | 2     | db         |
| Radar        | on/off| binary     |
| PIR          | on/off| binary     |


### Data Sending And Data Throughput
Resolution of each sensor will be between 3 seconds to 60 seconds i.e. (between 20 to 1 time per minute). This gives a maximum of 2.4 kbytes per hour and a minimum of 120 bytes per hour per sensors using 2 bytes per attribute. 
For on/off detection we have a maximum of 1.2kbytes (assuming the DB stores the minimum of 1 byte per entry) and 20 bytes.
For 1 pod we can expect to see ((4x2.4k) + (2x1.2k)) = **3.6kbytes per hour**.

####Total Throughput For 100 Pods Per Day
For a system where 100 pods are distributed over a building we can expect to see 0.36Mbytes / hour. Or 8.64Mbytes / day.
The system will store 1 year of data before resetting. So a DB of approximately **300Mb to 500Mb** will be expected over the year for 100 pods.

### Augmented Reality

## Features

### Sleep Function

### Alerting

### Data Format
