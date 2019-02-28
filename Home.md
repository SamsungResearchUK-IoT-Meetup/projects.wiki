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

