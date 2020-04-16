# Welcome to the Android-Arduino-Automotive wiki!

## Installing WiringPi (and pin allocation) – Raspberry Pi

### About

WiringPi is a PIN based GPIO access library written in C for the BCM2835, BCM2836 and BCM2837 SoC devices used in all Raspberry Pi. versions. It’s released under the GNU LGPLv3 license and is usable from C, C++ and RTB (BASIC) as well as many other languages with suitable wrappers (See below) It’s designed to be familiar to people who have used the Arduino “wiring” system1 and is intended for use by experienced C/C++ programmers. It is not a newbie learning tool.

### Install

Your PI should be up-to-date, therefore:

`sudo apt-get update && sudo apt-get upgrade`

Now we need git:

`sudo apt-get install git git-core`

Now we need git: Now WiringPi can be downloaded and installed:

`git clone git://git.drogon.net/wiringPi`
`cd wiringPi`
`./build`
`That’s it. To later upgrade to a newer version you can type the following command in that folder:`
`git pull origin`
`./build`

and the latest version is installed.

### Pin allocation

The pin assignment of wiringPi is not the same as that of the GPIOs.

To get information about your Raspberry Pi you can enter this command:

`gpio -v`

The easiest way to output the pin allocation is typing

`gpio readall`

because it is different on the various models.

### The pin assignment for Rev. 1 and Rev. 2

![The pin assignment for Rev. 1 and Rev. 2](https://tutorials-raspberrypi.com/wp-content/uploads/2014/11/pinbelegung-wiringpi-768x382.png)