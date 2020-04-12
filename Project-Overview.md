## GOALS AND MOTIVATION 

With the course ECEN 5013 - Advanced Embedded Software Development we got some experience with Linux Fundamentals and Bash Shell Scripting, and later dwelled into advanced topics like Socket Communication, Daemons, Build Tools - Buildroot and Yocto, Linked Lists, Circular Buffers and finally Character Drivers.

Embedded Systems are utilized in the real world to sense some data, perform some computation on the data, and produce an output(actuation) based on the computation. Our goal is to utilize the concepts learnt in this class and develop an Embedded System running on Linux, and deploy it for our application i.e. Environment Monitoring System.  

With some knowledge of the above concepts, we would like to further wet our hands into topics like Inter-Board Communication, Inter-Process Communication, and Free-RTOS.

## ENVIRONMENT MONITORING SYSTEM OVERVIEW

In our project Environment Monitoring System, we aim to build a system to monitor environment parameters like temperature and humidity. These sensor values will be processed and based on this, a buzzer and a status LED will be actuated.  

## System Block Diagram 

![System Block Diagram](https://github.com/cu-ecen-5013/final-project-akshita-bhasin/blob/master/wiki_images/Block%20Diagram%20AESD.jpg)
As shown in the block diagram above, we are using two development boards. The first board, BeagleBone Black will be running Linux OS and the second one, Tiva board will be running Free RTOS. All the sensors used in implementing our Environment Monitoring System, i.e. Temperature Sensor, Humidty Sensor and Air Quality Sensor will be interfaced with the BeagleBone Black Development kit using I2C communication protocol whereas all the processing and decision making for the sensors will be executed on the Tiva board.

We also plan to log the sensor values on a remote PC by establishing a socket connection between the BeagleBone Black and PC. 

Use of sensors:

* Humidity Sensor: This sensor will be used to find the relative humidity of the environment the sensor is placed in. 

* Temperature Sensor: This sensor will be used to find the temperature. 

Use of actuators:

* Buzzer: Alarm to indicate a crossed value in sensor.

* LED: Indicating environment quality.

# Target Build System
Buildroot is being used to setup the BeagleBone Black Hardware. 

# Hardware Platform

Two Hardware Platform will be used to implement this project.
* 1 BeagleBone Black running Linux
* 1 Tiva C Series(TM4C123G) LaunchPad running FreeRTOS

The boards mentioned above have been borrowed from the Department of Electrical and Computer Engineering, CU Boulder.

In addition to these, the following sensors will be used for the project:
*  Humidity Sensor
*  Digital Temperature Sensor

# Open Source Projects Used

* FreeRTOS

# Previously Discussed Content

* Buildroot
* Socket Programming
* Char-Driver Implementation

# New Content

This section includes topics not yet discussed in the course lectures.

* Inter-Board Communication - UART
* Inter process communication - message queues
* Sensor Interfacing - BeagleBone Board using I2C Driver
* FreeRTOS
* Communication Protocols - I2C, UART

# Shared Material

N/A 

# Source Code Organization

Buildroot Repository will be hosted at [Buildroot Respository](https://github.com/cu-ecen-5013/final-project-madhukararora)

Application code will be hosted in a repository at [BBB Application Repository](https://github.com/cu-ecen-5013/final-project-akshita-bhasin)

Tiva Implementation code will be hosted at [Tiva Implementation Repository](https://github.com/cu-ecen-5013/s20-environmental-monitoring-tiva)

# Group Overview

## Team project members:

* Akshita Bhasin
* Madhukar Arora

# Schedule Page
[Project Schedule](https://github.com/cu-ecen-5013/final-project-akshita-bhasin/wiki/Schedule)