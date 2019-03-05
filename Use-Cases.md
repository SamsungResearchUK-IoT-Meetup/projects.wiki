# MultiMode Sensor UseCases

This document describes all the use cases used for the Samsung Multimodal sensors used throughout the SRUK building.



## Use Case 1: The MultiMode Sensor gathers data from all sensors and sends to the Mozilla Gateway

**Primary Actor:** Sensor
Scope: Multimode sensor and mozilla IoT Gateway

**Brief:** The sensor reads values from all 6 sensors:
* Heat/Temperature -DHT22
* Moisture - BMP 280
* Light levels (lux) - BH1750
* Noise levels (dB) - LMV324
* PIR (digital) - SR501
* Radar (digital) - RCWL-0516
    
It then places them in the WoT schema and sends them to the Mozilla Gateway. This is done periodically. The period is set as a variable in the system between every 3 and 60 seconds (i.e. once every minute at a minimum and 20 times a minute as a maximum.) A UTC timestamp is provided with each reading. The format of the message is defined in [WoT Schema](https://iot.mozilla.org/wot/#properties-resource).

**Postconditions:**
* All sensor data can be viewed in the Mozilla Gateway interface.
* The SQLite DB has the record stored in SQL format for the multimode sensor data and contains the timestamp it was collected.

**Preconditions:**
* The multimode sensor has an active IP address.
* mDNS is working so that the Mozilla Gateway can find the device.
* The Mozilla Gateway is running and contactable.
* The sensor has been setup/configured via BLE or by a developer interface.

**Triggers:**
The user selects 'activate' on the BLE PWA Interface, or via a developer interface to activate the multimode sensor.

**Basic flow:**
1. The multimode sensor is set to 'activate'.
2. The multimode sensor reads config to find out how often it should read data.
3. The multimode sensor reads all values from sensors.
4. The multimode sensor populates the WoT schema.
5. The schema is sent via a rest interface to the Mozilla GW.
6. The OLED display represents the values for that read cycle on the display and if they were successfully sent.

Extensions:
