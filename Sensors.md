# Sensors

This section describes the sensors being used within the system. Each sensor will have it's own section with example code and descriptions on how it works.


## PIR Sensor

The SR-501 PIR sensor documentation can be found [here](https://www.mpja.com/download/31227sc.pdf). The pin configuration is:

### Pin Configuration

| Pin Number    | Pin Name               |Description        |
|---------------|------------------------|-------------------|
| 1             | Vcc                    | Input voltage is +5V for typical applications. Can range from 4.5V- 12V |
| 2             | High/Low Ouput (Dout)  | Digital pulse high (3.3V) when triggered (motion detected) digital low(0V) when idle(no motion detected |
| 3             | Ground                 | Connected to ground of circuit |

![PIR Image](https://github.com/SamsungResearchUK-IoT-Meetup/assets/blob/master/images/iot-main.png)
![PIR Image2](https://github.com/SamsungResearchUK-IoT-Meetup/projects/blob/master/micropython/assets/HC-SR501-PINOUT.jpg)


### Repeatable (H) Mode
In Repeatable(H) mode the output pin Dout will go high (3.3V) when a person is detected within range and goes low after a particular time (time is set by “Off time control” potentiometer). In this mode the output pin will go high irrespective of whether the person is still present inside the range or has left the area. The sensitivity can be set using the “sensitivity control” potentiometer

### Non Repeatable (L) Mode
In “I” mode the output pin Dout will go high (3.3V) when  a person is detected within range and will stay high as long as he/she stays within the limit of the Sensors range. Once the person has left the area the pin will go low after the particular time which can be set using the potentiometer. The sensitivity can be set using the “sensitivity control” potentiometer

