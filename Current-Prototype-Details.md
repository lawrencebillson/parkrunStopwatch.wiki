# Hardware
The current prototype is based on an Aruino Uno (ugh!). This wasn't the first choice but it does have some overwhelming advantages that are compelling. Most importantly: it's super easy for other people to reproduce for development/testing. 

The current hardware is:
* Arduino Uno R3
* RTC / EEPROM module - one of [these](http://forum.hobbycomponents.com/viewtopic.php?f=39&t=1365)
* LCD shield
* DC/DC boost converter to make effective use batteries


# Software
All of the code is being written in the Arduino 1.6 IDE. Currently, only the library that comes with the RTC/EEPROM module is required. The library can be grabbed from [here](https://github.com/dtu-mekatronik/HCRTC)
