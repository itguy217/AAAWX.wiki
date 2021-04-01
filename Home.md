# Welcome to the AAAWX wiki!
**AAAWX** stands for **Argent Adafruit Arduino Weather Station**

I found there was no weather stations setup with this Arduino Nano 33 IoT that was setup for sending sensor data to a MYSQL server and Weather Underground. I felt compiled to answer this call.

Setup your own weather station page with Weather Underground at: https://www.wunderground.com/pws/overview

This repository was created for weather enthusiasts that want to use the Arduino Nano 33 IoT board with Adafruit's BME280 sensor and Argent's anemometer, wind vane and rain gauge. Then use that data to send to a MYSQL database and then Weather Underground Personal Weather Station.

The .ino file references some libraries that you may need to update and if you get the AVR error, you will need to google search on how to fix the config to allow the library to function without error. It literally is a line where you need to add the nano 33 Iot to it.

**REQUIREMENT: A server that is a hardware server or a Virtual Machine (VM) with LAMP - Linux Apache MySQL PHP. Your Home Wireless Network or a wireless network**

**Weather measuring instruments: _[Argent's Wind / Rain Sensor Assembly_, Located at https://www.argentdata.com/catalog/index.php?cPath=29 ] [_Adufruit's BME280 sensor_]. [_Arduino Nano 33 IoT_, uses 5 volts].**


The PHP and CSS files you will add to your **_/var/www/html_** folder of your MYSQL server. You will also need to chmod those files to edit them.

Adminer is a Compact Database Manager if you don't want to use a full program like MYSQL Manager.