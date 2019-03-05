# Sensor Farm High Level Design (HLD)

This is the HLD for the Sensor Farm project to fit a number of open source sensors to capture data within the SRUK building. The project is being undertaken by the IoT Meetup Group as a way to expand our knowledge and have fun building and experimenting with prototype IoT devices.

## Introduction and Overview
The Sensor Farm Project seek to create a low cost, open source sensor framework which will inter-work with a gateway to allow data acquisition and data storage of sensor information. This HLD gives a high level view of the major components to be used, and the sub components (i.e. sensor on the sensor board).
Major software components will also be described. The features and functions for those components will be defined at a high level, with details to be given in any sub project folder.

The idea is to create a sensor ‘farm’ or ‘network’ in the SRUK premises that could collect data from around the building. This could then be analysed by the AI and ML teams. The ‘farm’ would use technology developed and demo'd by the OSG team in 2018 to gather data on a data privacy design started by the [Mozilla Web of Things Gateway](https://iot.mozilla.org/gateway/).

The Architecture of the sensor and gateway is show below:


![Architecture](https://github.com/SRUK-IoT-Meetup/assets/blob/master/images/wot_sensor_and_gateway.png)


## Gateway Device

The [Gateway Device](https://iot.mozilla.org/gateway/) is running on a Raspberry Pi 3B+. Current source code for the [gateway is here](https://github.com/mozilla-iot/gateway/blob/master/README.md). Features of this gateway above what is already provided out the box are:
* A UI element for our platform sensor TODO
* A data capture feature to pull data from a sensor and store in a database.
* A new data schema using WoT protocol. 
* A configuration function to allow configuration of the sensor network.

## Microcontrollers For Sensor Platform

The idea is to put a sensor platform in each meeting room to gather temperature, humidity, light levels, noise, PIR and radar for movement. The platform is to be done cheaply and easily so it could be used as a way to harvest data.

The architecture of each sensor is based around the same model, where different microcontrollers can use the same system components to obtain the same behavior. This is shown below:

![Sensor Architecture](https://github.com/SRUK-IoT-Meetup/assets/blob/master/images/wot_multimode_sensor.png)

1) Each sensor has it's own WoT schema which is part of the [WoT](https://iot.mozilla.org/wot/#properties-resource) resource with properties appropriate for that sensor. A WoT resource can contain multiple properties. And each property is handled and interpreted by the WoT schema for this device.

2) For the PoC, the sensor will have a very small OLED to allow users to view current sensor data being sampled on the device, connectivity, errors and warnings. The UI uses the OLED driver which can send data via the network or bluetooth stack. 

3) Multimode sensors will have other management functions such as 'on boarding' and 'setup' service. Those will interface directly to the BLE stack. This allows configuration to be done with a BLE enabled device.

For the first prototype a range of OS sensors have been tested with a Raspberry Pi Zero. Volume of data is made as low as possible since this might be deployed on a WiFi network which is already congested. The demo board will have:
* Heat/Temperature -[DHT22](https://learn.adafruit.com/dht/overview)
* Moisture - [BMP 280](https://www.bosch-sensortec.com/bst/products/all_products/bmp280)
* Light levels (lux) - [BH1750](https://www.mysensors.org/build/light-bh1750)
* Noise levels (dB) - [LMV324](https://cdn.sparkfun.com/datasheets/Sensors/Sound/LMV324.pdf)
* PIR (digital) - [SR501](https://www.mpja.com/download/31227sc.pdf)
* Radar (digital) - [RCWL-0516](https://ita.ovh/files/rcwl-0516.pdf)
* OLED (Display) - [SSD1306](https://cdn-shop.adafruit.com/datasheets/SSD1306.pdf)


### Raspberry Pi
![Rapi Image](https://github.com/SRUK-IoT-Meetup/assets/blob/master/images/rapi.png)

The Raspberry Pi Zero (W) provides the most usable and flexible system to prototype on. This board has already been used for most of the demos by the team during 2018. This will probably be the board first prototype'd with. This platform is capable of running C, C++, Python and JavaScript applications.

### ESP Espressif
![Espressif Image](https://github.com/SRUK-IoT-Meetup/assets/blob/master/images/espressif.png)
Espressif, a Chinese manufacturer is among the cheapest of the microcontrollers on offer. The ESP32 board seems to be the main board favored by the team. On this platform python and C are supported

### MicroPython
<img src="https://github.com/SRUK-IoT-Meetup/assets/blob/master/images/micropython.png" alt="MicroPython Image" width="200"/>

Micropython produce their own boards and a bare metal implementation version of python on the boards. At the time of writing this company are about to launch the pyboard-d which will provide a python platform containing WiFi and Bluetooth.

### Espruino
<img src="https://github.com/SRUK-IoT-Meetup/assets/blob/master/images/espruino.jpeg" alt="Espruino Image" width="100"/>

Since ARTIK is to be discontinued by Samsung the team have favored working with the Espruino board. The Espruino WiFi board has an ARM Cortex M4 processor and uses the ESP8266 WiFi module for networking. This board has a browser based IDE making it a good choice to prototype with.

## DataBase
The database to be used for this PoC is [SQLite](https://www.sqlite.org/index.html) which is already part of the Mozilla IoT stack. The Database is dimensioned to hold 1 year worth of data. Approx 300MB to 500Mb of data provided in 'Data Throughput' section.
 
## Services
**TODO - Services that will be running**

### Configuration
The device will be configured via a mobile device using a BLE interface. 
**TODO - Details of how this works**
For configuration the team are taking the Samsung Bluetooth WiFi Manager as a base. This is a Progressive Web Application (PWA) and will be part of the thingsdemo.samsunginter.net portal. Code for this is [detailed here](https://github.com/SamsungInternet/SamsungBluetoothWiFiManager).


### Onboarding
**TODO - Details of how this works**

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

### Total Throughput For 100 Pods Per Day
For a system where 100 pods are distributed over a building we can expect to see 0.36Mbytes / hour. Or 8.64Mbytes / day.
The system will store 1 year of data before resetting. So a DB of approximately **300Mb to 500Mb** will be expected over the year for 100 pods.

### Augmented Reality

## Features
**TODO - Define the features or link to the use cases for this design.**

### Sleep Function
**TODO - Define a function that will make the sensor go into a sleep mode. This could be a low power mode for certain conditions.**

### Alerting
**TODO - Define how alerting will work. This should discuss how someone would set an alert on a sensor, say 'temp' which could be above or below a max, min. And what it should do. **

### Data Format & Protocols
For the prototype work the WoT standard will be used to define all sensor related data. This is a simple json format used to define a ‘thing’. In this way sensors will become active and register automatically with a gateway. The sensor pod will define the sensor data. The gateway will receive and display this data.
Work will be required to ensure this data is saved on a DB for the WoT Mozilla Gateway.
An example of a WoT description taken from Mozilla's portal for a simple on/off switch would look something like:

```
Example 1: A simple Thing Description
{
  "name":"On/Off Switch",
  "description": "A web connected switch",
  "properties": {
    "on": {
      "title": "On/Off",
      "type": "boolean",
      "description": "Whether the lamp is turned on",
      "links": [{"href": "/things/lamp/properties/on"}]
    }
  }
}
```

