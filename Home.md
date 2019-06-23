# Welcome to the ESP8266-Alexa_Skills_Thermostat wiki!
This project provides control of an RCS TR15B thermostat that is connected to a Custom Solutions HomeVision Controller.
In addition to this hardware, HomeVisionXL software and the NetIO plug-in are required.

**Therefore, this project is aimed at a very specific (and small!) audience.**

## Credits:
This project is based on the work and guidance of _Nassir Malik_. See his YouTube tutorials at https://www.youtube.com/channel/UCn8v7OzXk7IqRdKZdf14yjA , specifically https://www.youtube.com/watch?v=OrhkuJiahDs, and code at https://github.com/nassir-malik.

TCP code used to talk to the HomeVision system is a modified version from _Big Dan the Blogging Man_ at <https://bigdanzblog.wordpress.com/2016/02/09/esp8266arduino-ide-communicating-with-tcp/>

## Overview of Connectivity
                    Home LAN                                     Cloud
    
     Amazon Echo/Dot      <--------------------->  |  <----->   Alexa Skill
                                                   |               |
                                               WiFi Router         | Http
                                                   |               |
     HomeVisionXL w/NetIO <---> ESP8266-01s <--->  |  <----->  Heroku Service
                          TCP                 Websocket


## Alexa Skill
The standard built-in smart home capabilities of Alexa are limited to commands like "turn on", "turn off", "set to 50%", etc., with no real data returns.
To provide "custom" command phrases to interact with the thermostat (e.g., "set to heat", "What's the temperature?",
and to get specific return information, like thermostat mode and temperature, an Alexa skill is required. Creating a skill is fairly straightforward. See https://developer.amazon.com/alexa. Take a look at the above YouTube Tutorial for general steps to create the skill. However, instead of the specific intent, sample utterences, intent slots and slot types mentioned there, use the following (also see [Alexa Skill Utterances](https://github.com/rebel7580/ESP8266-Alexa_Skills_Thermostat/blob/master/alexa%20skill%20utterences.txt)):


    Sample acceptable sentences:
      Alexa, Ask thermostat:
        what is the Temperature
        what is the setpoint
        what is the mode
        what is the status
        what's the Temperature
        what's the setpoint
        what's the mode
        what's the status
        get the Temperature
        get the setpoint
        get the mode
        get the status
        set mode to [heat|cool|off]
        set temperature to xx
        set temperature to xx degrees
	(Note: "set temperature" actually sets the setpoint.
         "temperature" is used here to avoid confusing Alexa w.r.t "set" and "setpoint".)

    Intent:
        thermostat

    Utterances:
        set mode to {state}
        set {instance} to {setting} degrees
        set {instance} to {setting}
        {question} the {instance}

    Intent Slots:
        question: List_question
        state: List_state
        instance: List_instance
        setting: AMAZON.NUMBER

    Slot Types:
        list_question: what is; synonym: what's, get
        list_state: heat;
                    cool; 
                    off
        list_instance: temperature; synonym: temp
                       setpoint; synonym: target, set point, setting
                       mode;
                       status;
        AMAZON.NUMBER

Here's the full [Alexa Skill JSON](https://github.com/rebel7580/ESP8266-Alexa_Skills_Thermostat/blob/master/alexa%20skill%20Skill.json))

## Heroku Service
An app running on Heroku's service is used to provide an intermediary between the Alexa skill and the ESP8266 running in your local network.
The Alexa skill will communicates with the Heroku app via http and with the ESP8266 via websockets.  Because the ESP8266 sets up a websocket connection to the Heroku app, no special port opening is required in your local network's firewall. Follow the instructions in the tutorial to set up your Heroku app, but use the button on the [README file](https://github.com/rebel7580/ESP8266-Alexa_Skills_Thermostat/blob/master/README.md) in _this_ Git Project! (You will need to sign up for a free Heroku account.)

## ESP8266 Sketch
Again, follow the tutorial -- 
In addition to setting your WiFi SSID and password, you will need to add in the IP address and Port of your NetIO plug-in. 

## Hardware
In its final form, I coupled the ESP8266 with a HiLetgo AMS1117 5v to 3.3v power module and mounted that on a 5v wall supply. The whole thing just plugs into a convenient power outlet. The board also has pins for programming in case there is a need to change the software.

![](https://github.com/rebel7580/ESP8266-Alexa_Skills_Thermostat/blob/master/20170904_135543%20editted.jpg)


