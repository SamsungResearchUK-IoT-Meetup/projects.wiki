# Scratch Area 
This is an area to jot down information you need to carry out tasks that will eventually be placed into a proper well written Wiki that everyone will understand!!!! :-) 


## Creating A Virtual Environment To Build Micropython Images
Micropython can be cross compiled for different architectures. This scratch page is to document issues and commands to get a working environment up and running. F

First we will create a private virtual environment so that our build process which uses python scripts will not be influenced by python modules and libraries that a user may typically download and install on their root machine. To see how to setup and install virtualenv [go here](https://gist.github.com/frfahim/73c0fad6350332cef7a653bcd762f08d)

To create your virtual environment do:
```bash
/> mkvirtualenv --python=/usr/bin/python3 microPython

Already using interpreter /usr/bin/python3
Using base prefix '/usr'
New python executable in /home/nherriot/virtalenv/microPython/bin/python3
Also creating executable in /home/nherriot/virtalenv/microPython/bin/python
Installing setuptools, pkg_resources, pip, wheel...done.

```
The mkvirtualenv command creates an area within your file system for your project files and updates environment variables to point to a local installation of a new python environment. The command **--python=/usr/bin/python3** tells virtualenv to use Python3 files. The **microPython**keyword is the name of the virtual environment.

### Setup Project Directory
Now you will be in your virtual environment. You know this from the output of your bash shell. It should show in brackets the name of the active virtual environment like this:

```bash
(microPython) nherriot@Zenbook-UX32A ~/virtalenv/microPython
```
Now create a project directory to hold micropython files

```bash
/> mkdir project
/> cd project
```

**Note** To deactivate your virtual environment you can type **deactivate** And to work on your virtual environment if you have deactivated it you type: **/> workon microPython**. This assumes that you created your virtual environment with the name 'micropython'.


## Debian, Ubuntu, Mint, and variants

The following packages will need to be installed before you can compile and run MicroPython:
* build-essential
* libreadline-dev
* libffi-dev
* git
* pkg-config (required at least in ubuntu 14.04)

To install these packages, use the following command:

```bash
/> sudo apt-get install build-essential libreadline-dev libffi-dev git pkg-config
```

Then, clone the repository to your local machine:

```bash
/> git clone --recurse-submodules https://github.com/micropython/micropython.git
```
Change directory to the Unix build directory:

```bash
cd ./micropython/ports/unix
```

## Creating A Build
To create a build for the source code and make the executable:

```bash
/>  make axtls
/>  make
```

At that point, you will have a functioning micropython executable, which may be launched with the command:
```bash
/>  ./micropython
```
