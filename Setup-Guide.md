# Setup Guide

The setup guide is written to help you get up and running with. The Wiki will point you to appropriate guides for initial setup - we can add no value here. But for instances to get a proper work flow setup, information is scattered across the internet. We have pulled this into one place to help you get up and running quickly.

## Micropython Setup Guide

There are many guides on getting started for Micropython. Unfortunately google dominates the listings with the ESP and Micropython. The place to get started with pyboard D, or the default pyboard [is here](https://docs.micropython.org/en/latest/pyboard/tutorial/script.html),

Once you have plugged in your board and got your hello world application running you may get frustrated in continually copying a file over, pressing the restart button on the board and attaching your (repl)[https://pythonprogramminglanguage.com/repl/]. It takes time! Even though this process is a huge step advantage over most other environments there is a way to do this in a more slick way.

### RSHELL Environment

The problem is we need to be able to put new code onto the device and have the code interpreted immediately while the system is still running. We want a way to have a python repl attached to our microcontroller directly and cut'n'paste new code directly onto the device. To do this we will:
1) Install a new 'shell' which allows us to interact with the board directly. Called 'rshell' and used to interact with our new board quickly.
2) Copy files to the board, then use the python functions on the board via the repl.
3) Be able to paste chunks of code into the repl and use the functions that we have newly added.
4) Re-read files via the command line, but still have our environment usable and running.

#### Install rshell

To do this we will create a virtual environment on our machine is you don't know about this or how to do it go to this setup guide in (creating python virtual environments)[https://www.pythonforbeginners.com/basics/how-to-use-python-virtualenv/]. In a nutshell - we are making sure we keep separate our python work with your installed python libraries already on your system. And we are also allowing the system to use different versions of python if needed. Once you have installed virtualenv move on to creating your environment.

From your command line let's create your virtual python environment.

```
/> mkvirtualenv --python=/usr/bin/python3 sruk-iot-meetup
/> workon sruk-iot-meetup
/> pip install rshell
```

#### Copying Files Via rshell

#### Pasting code via repl

#### Re-reading code and running without pressing reset

