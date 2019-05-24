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

![PIR Image2](https://github.com/SamsungResearchUK-IoT-Meetup/projects/blob/master/micropython/assets/HC-SR501-PINOUT.jpg)


### Repeatable (H) Mode
In Repeatable(H) mode the output pin Dout will go high (3.3V) when a person is detected within range and goes low after a particular time (time is set by “Off time control” potentiometer). In this mode the output pin will go high irrespective of whether the person is still present inside the range or has left the area. The sensitivity can be set using the “sensitivity control” potentiometer

### Non Repeatable (L) Mode
In “I” mode the output pin Dout will go high (3.3V) when  a person is detected within range and will stay high as long as he/she stays within the limit of the Sensors range. Once the person has left the area the pin will go low after the particular time which can be set using the potentiometer. The sensitivity can be set using the “sensitivity control” potentiometer

### PIR Setup
The PIR sensor is defaulted to 'Repeatable' mode. Meaning it will go 'high' when it detects movement and keeps it high for a wait period. To setup the sensor we reduce the wait period to it's minimum amount - 4 seconds - by turning the time delay adjust pot to the minimum amount. This gives a good signal pulse to be captured by the PIR driver and processed. 

### Testing The Driver
The driver for the sensor is [here](https://github.com/SamsungResearchUK-IoT-Meetup/projects/blob/master/micropython/test-programs/pir-sensor/sr_501_sensor.py). The sr_501_sensor.py file is really a wrapper over the micropython interrupt handlers. It allows you to create an object to manage your connection, get basic information from your PIR sensor and provide the object a callback function to be called when signals are detected from the PIR sensor.

#### Start PIR Sensor
A basic example with a sensor having pin 2 connected to X1 on the micropython board, pin 1 to VCC and pin 3 to ground (GND). You can easily create a PIR object and test with the following code:

```python
/> rshell
/> repl
>>> import pyb
>>> import time
>>> import sr_501_sensor
>>> from sr_501_sensor import PIR
>>> p1 = PIR(pir_pin_id='X1')        # Creates a PIR object
>>> p1.start()                       # Starts the PIR sensor to detect objects.
(True, None)
>>> PIR callback called with line number:  0
*** Test callback function ***
    Line value is:    0 
    Program Time is:  611147966
PIR callback called with line number:  0
```
#### Getting Statistics
To get statistics from the PIR sensor you can call the methods **pir_stats()** and **pir_total()** like this:

```python
>>> p1.pir_stats()
{'Last Event': 611150071, 'Trigger Events': 16, 'Start Time': 611145275}
>>>  
>>> p1.pir_total()
16
>>>
```
The **pir_total** method returns the total number of times the sensor has detected objects since the controller has been started. 

The **pir_stats** method returns three things:
1) the last time it detected an object, 
2) the start time of the PIR object **i.e. since the object was instantiated**; and 
3) how many times it has detected objects.

#### Detecting Current Activity
The PIR sensor has two methods to find out it's current state. There are two states to worry about here, the first tells you if the PIR sensor has been activated to detect objects and is called **is_active**.

The second method tells you if it is currently detecting something and is called **is_currently_active**. Things to note, **is_currently_active** is really useful as a debug tool. It allows you to find out if the pin is 'high' when issued. Examples of using the methods can be used like this:

```python
>>> p1.is_active()
True
>>> 
>>> p1.is_currently_active()
0
>>> p1.is_currently_active()
1
>>>
```

#### PIR Object Attributes
The PIR public Object Attributes can tell you the start time **start_time** of the PIR object, and the current PIR pin **pir_pin**. Examples of using the methods can be used like this:
```python
>>> p1.start_time
611145275
>>> p1.pir_pin
'X1'
>>>
```

#### Stopping the PIR
The PIR object can be stopped. In other words it will no longer report when objects are being detected via the interrupt handler using the **stop()** method. This can be run simple like:
```python
>>> p1.stop()
(True, 'OK')
>>>
```



## Microwave Radar Sensor
The RCWL-0516 Microwave Radar sensor documentation can be found [here](https://ita.ovh/files/rcwl-0516.pdf). There is also a GitHub repo with more information [here](https://github.com/jdesbonnet/RCWL-0516). The sensor works using Doppler effect with an output frequency around 3GHz. Again for detailed information on the electrical workings of the sensor please refer to the link above written by [Jdesbonnet](https://github.com/jdesbonnet).



The pin configuration is:

### Pin Configuration
| Pin   | Function |
| ---   | --- |
| 3V3   | 3.3V regulated output. Max 100mA (?)                  |
| GND   | Ground                                                |
| OUT   | Digital pulse high (3.3V) when triggered (motion detected). 0V normally. |
| VIN   | 4 - 28V supply voltage                                |
| CDS   | LDR 10-20k RL, U_LDR > 0.7V = On                      |

Here we use Pin 'GND', 'OUT' and 'VIN'. Where the ground (GND) is connected to the ground terminal of the micropython board, 'VIN' is connected to Pin 'VIN' ([Pin 5 on WBUS-DIP68](https://pybd.io/hw/wbus_dip68.html)) and 'OUT' is configured to the Pin used in your code to detect movement.

![RCWL-0516 board](https://github.com/jdesbonnet/RCWL-0516/blob/master/images/RCWL-0516-board.jpg)


### Microwave Radar Sensor Setup
The Microwave Radar sensor is defaulted to detect and hold the 'OUT' Pin high for 4 seconds after detecting movement. Meaning it will go 'high' when it detects movement and keeps it high for this wait period. 

### Testing The Driver
The driver for the sensor is [here](https://github.com/SamsungResearchUK-IoT-Meetup/projects/blob/master/micropython/test-programs/microwave-sensor/rcwl_0516_sensor.py). The rcwl_0516_sensor.py file is really a wrapper over the micropython interrupt handlers. It allows you to create an object to manage your connection, get basic information from your Microwave Radar sensor and provide the object a callback function to be called when signals are detected from the Microwave Radar sensor.

#### Start Microwave Radar Sensor
A basic example with a sensor having pin 3 connected to X1, pin 4 to VCC and pin 2 to ground (GND) on the [Micropython Board](https://pybd.io/hw/wbus_dip68.html ). You can easily create a Microwave Radar sensor object and test with the following code:

```python
/> rshell
/> repl
>>> import pyb
>>> import time
>>> import rcwl_0516_sensor
>>> from  rcwl_0516_sensor import MicrowaveRadar
>>> mr1 = MicrowaveRadar(mr_pin_id='X2')        # Creates a MicrowaveRadar object
>>> mr1.start()                                 # Starts the MicrowaveRadar sensor to detect objects.
(True, None)
>>> MicrowaveRadar callback called with line number:  1
*** Test callback function ***
    Line value is:    1 
    Program Time is:  611147966
MicrowaveRadar callback called with line number:  1
```
#### Getting Statistics
To get statistics from the MicrowaveRadar sensor you can call the methods **mr_stats()** and **mr_total()** like this:

```python
>>> mr1.mr_stats()
{'Last Event': 611150071, 'Trigger Events': 16, 'Start Time': 611145275}
>>>  
>>> mr1.mr_total()
16
>>>
```
The **mr_total** method returns the total number of times the sensor has detected objects since the controller has been started. 

The **mr_stats** method returns three things:
1) the last time it detected an object, 
2) the start time of the MicrowaveRadar object **i.e. since the object was instantiated**; and 
3) how many times it has detected objects.

#### Detecting Current Activity
The MicrowaveRadar sensor has two methods to find out it's current state. There are two states to worry about here, the first tells you if the MicrowaveRadar sensor has been activated to detect objects and is called **is_active**.

The second method tells you if it is currently detecting something and is called **is_currently_active**. Things to note, **is_currently_active** is really useful as a debug tool. It allows you to find out if the pin is 'high' when issued. Examples of using the methods can be used like this:

```python
>>> mr1.is_active()
True
>>> 
>>> mr1.is_currently_active()
0
>>> mr1.is_currently_active()
1
>>>
```

#### MicrowaveRadar Object Attributes
The MicrowaveRadar public Object Attributes can tell you the start time **start_time** of the MicrowaveRadar object, and the current MicrowaveRadar pin **mr_pin**. Examples of using the methods can be used like this:
```python
>>> mr1.start_time
611145275
>>> mr1.mr_pin
'X2'
>>>
```

#### Stopping the MicrowaveRadar
The MicrowaveRadar object can be stopped. In other words it will no longer report when objects are being detected via the interrupt handler using the **stop()** method. This can be run simple like:
```python
>>> mr1.stop()
(True, 'OK')
>>>
```

## OLED Display

The OLED Display driver documentation can be found [here](https://cdn-shop.adafruit.com/datasheets/SSD1306.pdf). The OLED Display driver is a monochrome 128x64 Dot Matrix display. The version used in the lab is controlled over an I2C protocol Pin. Fortunately there is already a driver written for this display which is [here](https://github.com/micropython/micropython/blob/master/drivers/display/ssd1306.py). This driver file is copied locally to our project directory and used to control the display.

The pin configuration is:

### Pin Configuration

| Pin Number    | Pin Name               |Description        |
|---------------|------------------------|-------------------|
| 1             | Ground                 | Connected to ground of circuit |
| 2             | Vcc                    | Vcc between 3.3V to 5V |
| 3             | SCL                    | I2C Clock line    |
| 4             | SDA                    | I2C Data line     |

![PIR Image2](https://github.com/SamsungResearchUK-IoT-Meetup/projects/blob/master/micropython/assets/oled.png)

The image above is slightly different to the lab version in that Ground (GND) and Power (Vcc) are reversed. To use the OLED display we connected Pins:
* Pin 1 to GND (Pin 1 or 2 on the [WBUS-DIP68](https://pybd.io/hw/wbus_dip68.html))
* Pin 2 to VIN (Pin 5 on WBUS-DIP68)
* Pin 3 (SCL) to X9 (Pin 48 on WBUS-DIP68). You can see Pins used on the microcontroller for I2C [here](https://pybd.io/hw/pybd_sfxw.html).
* Pin 3 (SDC) to X10 (Pin 50 on WBUS-DIP68). You can see Pins used on the microcontroller for I2C [here](https://pybd.io/hw/pybd_sfxw.html).

The OLED Display uses the I2C bus on the microcontroller. To find out what possible Pin's can be used for the I2C bus you can [check here](https://store.micropython.org/media/products/PYBD_SF2_W4F2_ds2.jpg). Possible Pin's are X9, X10 and Y9 and Y10 for SCL (clock) and SDA (data) lines respectively. i.e. there are 2 I2C bus controllers that are exposed on the board.

 









