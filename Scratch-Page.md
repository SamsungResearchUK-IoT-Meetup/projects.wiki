# Scratch Area 
This is an area to jot down information you need to carry out tasks that will eventually be placed into a proper well written Wiki that everyone will understand!!!! :-) 


## Creating A Virtual Environment To Build Micropython Images
Micropython can be cross compiled for different architectures. This scratch page is to document issues and commands to get a working environment up and running. F

First we will create a private virtual environment so that our build process which uses python scripts will not be influenced by python modules and libraries that a user may typically download and install on their root machine. To see how to setup and install virtualenv [go here](https://gist.github.com/frfahim/73c0fad6350332cef7a653bcd762f08d)

To create your virtual environment do:
```bash
/> mkvirtualenv --python=/usr/bin/python3 microPytho
```
