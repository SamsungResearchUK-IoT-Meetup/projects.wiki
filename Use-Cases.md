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


***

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

**Extensions:**
1. The user selects an incorrect password.
2. The Multimode sensor presents a 'failed to connect' error and allows the user to try again.



***

## Use Case 3: A user can change the transmission of data for all sensors between 3 and 20 times per minute using a PWA.

**Primary Actor:** MultiMode Sensor

**Scope:** Multimode sensor and any Web Connected Device

**Brief:** 

The Multimode sensor has a sampling period which can be between 3 and 20 seconds. It presents a BLE interface with [GATT](https://www.bluetooth.com/specifications/gatt/generic-attributes-overview) to allow selection of a sampling period. The user using a mobile device with a PWA can change this value via a BLE interface between the max and min values. If the device is connected the sampling period is updated to the Mozilla IoT Gateway.

**Postconditions:**
* The Multimode sensor changes the sampling frequency of it's sensors.

**Preconditions:**
* The Multimode sensor is on.
* There is an available WiFi connection.
* It is connected to a Mozilla IoT Gateway.

**Triggers:**
The user selects and changes the sampling frequencey from a selection box on the PWA.

**Basic flow:**
1. The multimode sensor is powered on and already connected.
2. A user opens up https://thingsdemo.samsunginter.net and connects to the BLE interface of the Multimode sensor.
3. A user selects a sampling frequency from the drop down selection box.
4. The Multimode sensor updates the sampling frequency attributes.
5. The Multimode sensor changes the frequency of data sent to the Mozilla IoT Gateway corresponding to the new values..
6. The OLED display on the Multimode sensor displays the new 'Sampling Rate'.
7. The Multimode sensor displays the new 'Sampling Rate' on the BLE interface.

**Extensions:**



***

## Use Case 4: A user can select to display data from only one sensor using a PWA.

**Primary Actor:** MultiMode Sensor

**Scope:** Multimode sensor and any Web Connected Device

**Brief:** 

The Multimode sensor has 6 sensors which are:
* Heat/Temperature -DHT22
* Moisture - BMP 280
* Light levels (lux) - BH1750
* Noise levels (dB) - LMV324
* PIR (digital) - SR501
* Radar (digital) - RCWL-0516
It presents a BLE interface with [GATT](https://www.bluetooth.com/specifications/gatt/generic-attributes-overview) to allow selection of display of 1 or all of the sensors. The user using a mobile device with a PWA can change this value via a BLE interface to display only the single sensor value, or all of them. If the user selects a single sensor value, the OLED display will show only this sensor and the daily max/min values. Otherwise all values are displayed i.e. the default position.

**Postconditions:**
* The Multimode sensor changes the OLED display to correspond to the user input i.e. A single sensor value or all values.

**Preconditions:**
* The Multimode sensor is on.
* There is an available WiFi connection.
* It is connected to a Mozilla IoT Gateway.

**Triggers:**
The user selects and changes values for the display of sensor data.

**Basic flow:**
1. The multimode sensor is powered on and already connected.
2. A user opens up https://thingsdemo.samsunginter.net and connects to the BLE interface of the Multimode sensor.
3. A user selects a sensor display from the drop down selection box.
4. A user selects a particular sensor to set display to, or 'display all' sensor values.
5. The Multimode sensor updates the OLED screen to display a single sensor value with max/min values, otherwise it only displays the default screen.

**Extensions:**



***

## Use Case 5: A user can make a sensor stop and start transmitting data using a PWA.

**Primary Actor:** MultiMode Sensor

**Scope:** Multimode sensor and any Web Connected Device

**Brief:** 
The Multimode sensor will send data for each sensor appropriate to the sampling rate configured (between every 3 and 20 seconds). This can be switched off via the PWA. The Multimode Sensor presents a BLE interface with [GATT](https://www.bluetooth.com/specifications/gatt/generic-attributes-overview) to allow the control of sending of sensor data. The user, using a mobile device with a PWA can change this value via a BLE interface to switch the data on or off. If the user selects to switch data off, the OLED display will show data sending is 'off'. If the user selects to switch the data on, the OLED display will show data sending is 'on'. In the 'off' position no data is transmitted to the Mozilla IoT Gateway.

**Postconditions:**
* The Multimode sensor changes the OLED display to correspond to the user input i.e. data sending is 'on' or 'off. * When data sending is switched to 'off' there is no more transmission of 'events' to the Mozilla IoT Gateway.
* The Multimode sensor sends a [WoT message](https://iot.mozilla.org/wot/#events-member) to the Mozilla IoT Gateway to inform it that 'event notification' is off. This allows the Gateway to be in sync from a UI perspective.

**Preconditions:**
* The Multimode sensor is on.
* There is an available WiFi connection.
* It is connected to a Mozilla IoT Gateway.

**Triggers:**
The user selects and changes values for the transmission of sensor data to be off (or on).

**Basic flow:**
1. The multimode sensor is powered on and already connected.
2. A user opens up https://thingsdemo.samsunginter.net and connects to the BLE interface of the Multimode sensor.
3. A user selects a sensor transmission of data to be 'on' or 'off'.
4. The Multimode sensor updates the OLED screen to display data transmission to be 'on' or 'off'.
5. The Multimode sensor sends a WoT JSON message to deactivate events for this sensor.

**Extensions:**



***

## Use Case 6: A user can select to see the max and minimum values from any sensor on the Multimode Sensor using a PWA.

**Primary Actor:** MultiMode Sensor

**Scope:** Multimode sensor and any Web Connected Device

**Brief:** 
The Multimode sensor will send data for each sensor appropriate to the sampling rate configured (between every 3 and 20 seconds). The maximum and minimum values are stored for each sensor with a time stamp for that day and since the Multimode Sensor has been in use. The Multimode Sensor presents a BLE interface with [GATT](https://www.bluetooth.com/specifications/gatt/generic-attributes-overview) to allow the control of viewing the maximum and minimum values or any sensor - shown below:
* Heat/Temperature -DHT22
* Moisture - BMP 280
* Light levels (lux) - BH1750
* Noise levels (dB) - LMV324
* PIR (digital) - SR501
* Radar (digital) - RCWL-0516
The user, using a mobile device with a PWA can select a sensor and request 'Maximum' and 'Minimum values. If the user selects to view maximum and minimum values for a particular sensor, the OLED display will show:
* The current sensor data
* It's daily maximum/minimum
* The all time maximum/minimum
The PWA will also receive those values and display them.

**Postconditions:**
* The Multimode sensor changes the OLED display to show the maximum/minimum values for the chosen sensor for that day and all time. 
* The PWA displays the same data presented on the OLED display.

**Preconditions:**
* The Multimode sensor is on.
* There is an available WiFi connection.

**Triggers:**
The user selects and chooses to see maximum/minimum data for a particular sensor via the PWA

**Basic flow:**
1. The multimode sensor is powered on and already connected.
2. A user opens up https://thingsdemo.samsunginter.net and connects to the BLE interface of the Multimode sensor.
3. A user selects a sensor and to view the maximum and minimum data.
4. The Multimode sensor updates the OLED screen to display the current, daily maximum/minimum and all time maximum/minimum values.

**Extensions:**



***


## Use Case 7: A user can select to set an alert on any measured value on the Multimode Sensor via a PWA.
**TO BE DONE**




## Use Case 8: A user can change the transmission of data for all sensors between 3 and 20 times per minute using an AR interface.
**TO BE DONE**

## Use Case 9: A user can select to display data from only one sensor using an AR interface.
**TO BE DONE**

## Use Case 10: A user can make a sensor stop and start transmitting data using an AR interface.
**TO BE DONE**

## Use Case 11: A user can select to see the max and minimum values from any sensor on the Multimode Sensor using an AR interface.
**TO BE DONE**

## Use Case 12: A user can select to set an alert on any measured value on the Multimode Sensor via an AR interface.
**TO BE DONE**


***

## Use Case 13: On the Mozilla IoT Gateway the Multimode sensor displays all current values measured by it.

**Primary Actor:** Mozilla IoT Gateway

**Scope:** Multimode sensor and Mozilla IoT Gateway

**Brief:** 
The Mozilla IoT Gateway has an auto find function which allows it to [find IoT 'Things'](https://iot.mozilla.org/wot/#web-thing-rest-api) conforming to the [WoT API](https://iot.mozilla.org/wot/#introduction). The Multimode sensor will respond to requests from the Mozilla IoT Gateway to discover sensor properties. The Mozilla IoT Gateway will provide a UI consistent with the sensors on the Multimode Sensor. This requires a new Samsung Multimode Sensor to be written.
 
The Multimode sensor UI on the Gateway will display all six sensor values and an appropriate 'units' with UI displays for each type. The sensors are:
* Heat/Temperature - Showing a thermometer icon
* Moisture - Showing a water droplet icon
* Light levels (lux) - Showing a sun icon
* Noise levels (dB) - Showing a speaker icon
* PIR (digital) - Showing a sensing heat icon
* Radar (digital) - Showing a radar icon
The user, using a mobile device with a PWA can select a sensor and request 'Maximum' and 'Minimum values. If the user selects to view maximum and minimum values for a particular sensor, the OLED display will show:
* The current sensor data
* It's daily maximum/minimum
* The all time maximum/minimum

**Postconditions:**
* The Mozilla Gateway displays current values of the sensors and icons for each sensor attached to the main Multimode sensor icon.

**Preconditions:**
* The Multimode sensor is on.
* There is an available WiFi connection.
* The Multimode sensor is discoverable via mDNS or manually configured via the Gateway.

**Triggers:**
The user selects and adds the Samsung Multimode Sensor plugin for the Mozilla Gateway.

**Basic flow:**
1. The multimode sensor is powered on and already connected.
2. The Mozilla IoT Gateway is up and running.
3. The user adds the Samsung Multimode sensor plugin.
4. The user adds the Samsung Multimode sensor.
5. The Mozilla IoT Gateway discovers the new sensor and displays it.

**Extensions:**


***


## Use Case 14: The Mozilla IoT Gateway stores results from the Multimode sensor in an SQLite Database.

**Primary Actor:** Mozilla IoT Gateway

**Scope:** Multimode sensor and Mozilla IoT Gateway

**Brief:** 
The Mozilla IoT Gateway stores data obtained from the Samsung Multimode Sensor. The Mozilla IoT Gateway has a new admin interface to allow data to be stored from sensors. The UI shows data storage to be 'on' or 'off. The UI should show the current size of the database in megabytes and a button to delete the sensor data. If the data is deleted, only the sensor data gathered will be removed from the database.
 
The Multimode sensor UI on the Gateway will save all six sensor values and an appropriate 'units' with UI displays for each type linked to a UTC time stamp when data saving is switched on. The sensors are:
* Heat/Temperature - Showing a thermometer icon
* Moisture - Showing a water droplet icon
* Light levels (lux) - Showing a sun icon
* Noise levels (dB) - Showing a speaker icon
* PIR (digital) - Showing a sensing heat icon
* Radar (digital) - Showing a radar icon

**Postconditions:**
* The Mozilla Gateway displays current values of the sensors and icons for each sensor attached to the main Multimode sensor icon.
* The UI admin page shows the database size increasing with data being sampled.

**Preconditions:**
* The Multimode sensor is on.
* There is an available WiFi connection.
* The Multimode sensor is discoverable via mDNS or manually configured via the Gateway.
* The data storage flag is set as on.

**Triggers:**
The user selects the data storage flag to be on for the Mozilla Gateway.

**Basic flow:**
1. The multimode sensor is powered on and already connected.
2. The Mozilla IoT Gateway is up and running.
3. The user adds the Samsung Multimode sensor plugin.
4. The user adds the Samsung Multimode sensor.
5. The Mozilla IoT Gateway discovers the new sensor and displays it.
6. The user selects 'data storage' to be on in the admin interface.

**Extensions:**
1. The user deletes the sensor data via the admin interface.
2. The data is removed from the database.

1. The user switches 'off' data storage.
2. The data is no longer stored on the data base.