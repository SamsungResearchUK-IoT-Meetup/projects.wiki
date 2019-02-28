# Welcome to the Project wiki!

![IoT Main Image](/SRUK-IoT-Meetup/assets/blob/master/images/iot-main.png)

This details our HLD, designs, use cases, plans and code for our Sensor Farm Project.

## Introduction
This project was born out of a conversations with the AI group and the Open Innovations team. In a nutshell, one of the issues in building and creating AI systems is selecting and training algorithms. It takes a lot of data for a machine learning algorithm to work properly. Even simple problems can take 1000's of examples. For image or speech it can take millions. Data that is used for training sets may have issues, it could be nonrepresentational, poor quality, contain irrelevant features or the data may be overfilled (overgeneralized). 
There are companies offering training sets (at a cost), but why not build our own for building management? It would allow the R&D facility to produce and work with it's own data set. 


### The Idea
The IoT Meetup team have agreed to get involved with a Proof of Concept (PoC) that will contain a WiFi and BLE enabled sensor that can measure a number of attributes and store them on local gateways. The Sensors must be cheap, easy to program, and be used with other open technologies.
Each meeting room and area will have a sensor deployed that will measure:
* temperature;
* light levels;
* humidity;
* noise;
* vibration;
* passive infra-red (PIR);
* radar for movement and 
* volatile organic compounds. 

The sensors will allow configuration via a mobile device. Data will be sent to an IoT Gateway - which is using the [Mozilla IoT Gateway](https://iot.mozilla.org/gateway/). The data will be stored in a DB and a data pipeline will be used to pull data and processed by the AI team.


News items from the last 2 months. Yes 2 months since we last met up!
* Challenge from Pajmen (Open Innovations). He has challenged us to add a sensor that is unusual. HQ are more inclined to support projects with some novel aspect. Ideas on a post card!
* Help required! How many gateways should we have? One per floor? Does anyone wish to be a maintainer of a gateway? So that they have root over that device and familiar enough to ensure they can bring up, login, update software etc..
* News from [FOSDEM](https://fosdem.org/2019/). Nicholas will show off and demo the new WiFi enabled Espruino and the Pyboard-D which has a novel way to connect a microcontroller to the PCB with devices and sensors. i.e. MCU's onto established PCB's.


### Part 1

For this we will be looking at:
1.  Identify the active pins that your setup will use. There should be a +ve, -ve, clock pin and data pin.
2.  Run a program which will blink a light.
3.  Learn the basics of how the micro controller feeds data along a pin which gets latched and input via the clock pin.
4.  Learn about other protocols that are typically used on micro controllers such as SPI, and I2C (pronounced 'Eye squared C'.
5.  Understand why we do this.


## Part 2

All about our main track. A project about connected the building to collect metrics to be used by the AI teams.
This will take the format of: 

### Top Level
Overview of the whole system. From backend to gateway and onto microcontollers.

### Subsystems
Subsystems will be the following:
* Database to use. SQL postgres. Running on SBC's.
* Gateway. Mozilla IoT Gateway holding the comms channel between sensors and gateway. This will also take into account how to connect to the system from the outside of the WiFi network using a privacy first design.
* Microconrollers. The microcontrollers being used (Rapi, ESP boards, Espruino and Micropython).
* Use Cases. Top down use cases of what we need to be able to do with the system.
* Sensors. The list of sensors we will be using and ideas on how to connect.

### Oustanding Work.
Discuss our KANBAN. Let people decide how we do this. Who wants to be involved? Who wants to do what?


The main thing for this month is learning about hopefully using a library that implements a protocol for you which you will use to exploit the LED strip. There are a limited number of pin's that you can control on a microcontroller - so when you need to control many things using a bus protocol allows you to take advantage of using fewer pins to control many things. Go [here](https://github.com/SRUK-IoT-Meetup/Meetup2/wiki/What-We-Will-Cover) for more details.


## Micro Controllers

We are using 4 different types of micro controllers and miniature computers. 
* The [Raspberry Pi](https://www.raspberrypi.org/) version 3 and zero(W).
* The ARM [Mbed](https://account.mbed.com)
* [Micropython](https://micropython.org/) micro controller.
* [Espressif ESP board](https://www.espressif.com/en/products/hardware/esp32/overview) and derivatives.

## Also Rans

I'm interested in looking at the Espruino and have one with WiFi on board for testing with.

 