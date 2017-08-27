# Welcome to the ESP8266-Alexa_Skills_Thermostat wiki!
This project provides control of an RCS TR15B thermostat that is connected to a Custom Solutions HomeVision Controller.
IN addition to this hardware, HomeVisionXL software and the NetIO plug-i are required.

**Therefore, this project is aimed at a very specific (and small!) audience.**

## Credits:
This is based on the work of Nassir Malik. See his Youtube tutorials at <https://www.youtube.com/channel/UCn8v7OzXk7IqRdKZdf14yjA> and code at <https://github.com/nassir-malik>

TCP code used to talk to the HomeVision system is a modified version from Big Dan the Blogging Man at <https://bigdanzblog.wordpress.com/2016/02/09/esp8266arduino-ide-communicating-with-tcp/>

## Overview

     Amazon Echo/Dot           <--->              |    <--->   Alexa Skill
                                                  |               |
                                              WiFi Router         | Http
                                                  |               |
     HomeVsionXL w/NetIO <---> ESP8266-01s <--->  |    <--->  Heroku Service
                          TCP                 Websocket






