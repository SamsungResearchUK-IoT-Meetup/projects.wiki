# MultiMode Sensor UseCases

This document describes all the use cases used for the Samsung Multimodal sensors used throughout the SRUK building.



## Use Case 1: The MultiMode Sensor gathers data from all sensors and sends to the Mozilla Gateway

**Primary Actor:** Sensor

**Scope:** Multimode sensor and mozilla IoT Gateway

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


## Use Case 2: The MultiMode Sensor allows devices to configure WiFi over a Bluetooth Low Energy interface via a PWA.
**Primary Actor:** MultiMode Sensor

**Scope:** Multimode sensor and any Web Connected Device

**Brief:** The Multimode sensor reads WiFi SSID values local to it. WiFi SSID values are stored in an array and updated periodically via WiFi scanning. The multimode sensor presents a BLE interface with [GATT](https://www.bluetooth.com/specifications/gatt/generic-attributes-overview) attributes that allow the selecting of an available SSID and providing the password to that SSID. 

A mobile device with a PWA uses Web Bluetooth to allow configuration of the [GATT](https://www.bluetooth.com/specifications/gatt/generic-attributes-overview) attributes presented by the Multimode sensor. 

**Postconditions:**
* The Multimode sensor connects to a SSID.
* An IP address is obtained.
* The mDNS broadcasts it's interface to any Gateway devices

**Preconditions:**
* The Multimode sensor is on.
* There is an available WiFi connection.

**Triggers:**
The user selects an available SSID from a selection box on the PWA, an inputs a valid password.

**Basic flow:**
1. The multimode sensor is powered on and runs a daemon to scan WiFi and enable a BLE [GATT](https://www.bluetooth.com/specifications/gatt/generic-attributes-overview).
2. A user opens up https://thingsdemo.samsunginter.net and connects to the BLE interface of the Multimode sensor
3. A user selects an available SSID from the selection box and inputs a valid password.
4. The Multimode sensor connects to the SSID and obtains an IP address.
5. The Multimode sensor enables mDNS and broadcasts it's interface.
6. The OLED display on the Multimode sensor displays 'connected'.
7. The Multimode sensor displays 'connected' on the BLE interface.

Extensions:
1. The user selects an incorrect password.
2. The Multimode sensor presents a 'failed to connect' error and allows the user to try again.



## Use Case 3: A user can change the transmission of data for all sensors between 3 and 20 times per minute using a PWA.

## Use Case 4: A user can select to display data from only one sensor using a PWA.

## Use Case 5: A user can make a sensor stop and start transmitting data using a PWA.

## Use Case 6: A user can select to see the max and minimum values from any sensor on the Multimode Sensor using a PWA.

## Use Case 7: A user can select to set an alert on any measured value on the Multimode Sensor via a PWA.


## Use Case 8: A user can change the transmission of data for all sensors between 3 and 20 times per minute using an AR interface.

## Use Case 9: A user can select to display data from only one sensor using an AR interface.

## Use Case 10: A user can make a sensor stop and start transmitting data using an AR interface.

## Use Case 11: A user can select to see the max and minimum values from any sensor on the Multimode Sensor using an AR interface.

## Use Case 12: A user can select to set an alert on any measured value on the Multimode Sensor via an AR interface.

## Use Case 13: On the Mozilla IoT Gateway the Multimode sensor displays all current values measured by it.

## Use Case 14: The Mozilla IoT Gateway stores results from the Multimode sensor in an SQLite Database.





