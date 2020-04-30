## GOALS AND MOTIVATION 

With the course ECEN 5013 - Advanced Embedded Software Development we got some experience with Linux Fundamentals and Bash Shell Scripting, and later dwelled into advanced topics like Socket Communication, Daemons, Build Tools - Buildroot and Yocto, Linked Lists, Circular Buffers and finally Character Drivers.

Embedded Systems are utilized in the real world to sense some data, perform some computation on the data, and produce an output(actuation) based on the computation. Our goal is to utilize the concepts learnt in this class and develop an Embedded System running on Linux, and deploy it for our application i.e. Environment Monitoring System.  

With some knowledge of the above concepts, we would like to further wet our hands into topics like Inter-Board Communication, Inter-Process Communication, and Free-RTOS.

## ENVIRONMENT MONITORING SYSTEM OVERVIEW

In our project Environment Monitoring System, we aim to build a system to monitor environment parameters like temperature and ambient light conditions (Update : Earlier planned to use a humidity sensor). These sensor values will be processed and based on this, a buzzer and a status LED will be actuated.  

## System Block Diagram 

![System Block Diagram](https://github.com/cu-ecen-5013/final-project-akshita-bhasin/blob/master/wiki_images/AESD%20BLOCK%20DIAGRAM.jpg)

As shown in the block diagram above, we are using three development boards. The two BeagleBone Black boards will be running Linux OS and the third, TIVA board will be running FreeRTOS. All the sensors used in implementing our Environment Monitoring System, i.e. Temperature Sensor and Ambient Light Sensor will be interfaced with the  Client BeagleBone Black Development kit using I2C communication protocol whereas all the processing and decision making for the sensors will be executed on the TIVA board.

We also plan to log the sensor values on another BeagleBone Black(Server in this case)by establishing a socket communication between the server BeagleBone and the client BeagleBone. 

Use of sensors:

* Ambient Light Sensor: This sensor will be used to find the ambient light conditions of the environment the sensor is placed in. 

* Temperature Sensor: This sensor will be used to find the temperature. 

Use of actuators:

* Buzzer: Alarm to indicate a crossed value in temperature sensor.

* LED: Indicating a dim condition in the environment.

# Target Build System
Buildroot is being used to setup the BeagleBone Black Hardware. 

# Hardware Platform

Two Hardware Platform will be used to implement this project.
* 2 BeagleBone Black running Linux
* 1 TIVA C Series(TM4C123G) LaunchPad running FreeRTOS

The boards mentioned above have been borrowed from the Department of Electrical and Computer Engineering, CU Boulder.

In addition to these, the following sensors will be used for the project:
*  Ambient Light Sensor VEML6030
*  Digital Temperature Sensor TMP102

# Open Source Projects Used

* FreeRTOS

# Previously Discussed Content

* Buildroot
* Socket Programming

# New Content

This section includes topics not yet discussed in the course lectures.

* Inter-Board Communication - UART
* Inter process communication - message queues, shared memory
* Sensor Interfacing - BeagleBone Board using I2C Driver
* FreeRTOS
* Communication Protocols - I2C, UART

# Shared Material

FreeRTOS 

# Source Code Organization

Buildroot Repository will be hosted at [Buildroot Respository](https://github.com/cu-ecen-5013/final-project-madhukararora)

Application code will be hosted in a repository at [BBB Application Repository](https://github.com/cu-ecen-5013/final-project-akshita-bhasin)

TIVA Implementation code will be hosted at [TIVA Implementation Repository](https://github.com/cu-ecen-5013/s20-environmental-monitoring-tiva)

# Update

## Dropped Humidity Sensor
Earlier we planned on using a Humidity Sensor to monitor the humidity in the environment system we planned to build. Unfortunately, the sensor burned out and we could not procure another one well in time to implement that. Instead, we borrowed an ambient light sensor to monitor the ambient light conditions of the environment the sensor is placed in. 

## Used another BeagleBone Black to log sensor values
Instead of using a PC to log sensor values, we are using another BeagleBone Black as client to log the values received from server BeagleBone.  

# Group Overview

## Team project members:

* Akshita Bhasin
* Madhukar Arora

# Student Video Demos
[Akshita Bhasin](https://github.com/cu-ecen-5013/final-project-akshita-bhasin/wiki/Akshita's-Final-Project-Video)

[Madhukar Arora](https://github.com/cu-ecen-5013/final-project-akshita-bhasin/wiki/Madhukar's-Final-Project-Video)


# Schedule Page
[Project Schedule](https://github.com/cu-ecen-5013/final-project-akshita-bhasin/wiki/Schedule)