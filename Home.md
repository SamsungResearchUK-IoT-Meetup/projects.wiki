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

### High Level Design
The WiKi contains a [HLD of the project](https://github.com/SRUK-IoT-Meetup/projects/wiki/High-Level-Design). It's accessible from the right top panel menu called 'pages'. When you open this panel you can also select any other page that has been added to this Wiki.

### Setup Guide
The Wiki contains setup guides which help you get a microcontroller configured to be able to run the programs that are written in this repository. The guides will take you from initial plugin of the device to your normal work flow. In many cases, the Wiki will point you to the official guide to get up and running, but where it adds value is to setup a proper developer work flow which in many cases is not easy to find in one place.

The micropython workflow setup guide [is here](https://github.com/SRUK-IoT-Meetup/projects/wiki/Setup-Guide)