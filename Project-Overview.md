## GOALS AND MOTIVATION 

The coursework for ECEN 5013 - Advanced Embedded Software Development began with Linux Fundamentals and Bash Shell Scripting, and later progressed into more advanced topics like Socket Communication, Daemons, Build Tools - Buildroot and Yocto, Linked Lists, Circular Buffers and finally Character Drivers. After gaining some experience in these concepts, our motivation is to further wet our hands into topics like Inter-Board Communication, Inter-Process Communication, and Free-RTOS.

Embedded Systems are utilized in the real world to sense some data, perform some computation on the data, and produce an output(actuation) based on the computation. Our goal is to utilize the concepts learnt in this class and develop an Embedded System running on Linux, and deploy it for an application i.e. Environment Monitoring System.  

The idea of doing an inter-board communication between the BeagleBone and TIVA board (such that sensor data aquistion lies on one board and control lies on the other board) has been taken from earlier semester AESD coursework. 

## ENVIRONMENT MONITORING SYSTEM OVERVIEW

In our project Environment Monitoring System, we aim to build a system to monitor environment parameters like temperature, humidity and air quality. 

## System Block Diagram 

![System Block Diagram](https://github.com/cu-ecen-5013/final-project-akshita-bhasin/blob/master/wiki_images/Block%20Diagram%20AESD.jpg)
As shown in the block diagram above, we are using two development boards. The first board, BeagleBone Black will be running Linux OS and the second one, Tiva board will be running Free RTOS. All the sensors used in implementing our Environment Monitoring System, i.e. Temperature Sensor, Humidty Sensor and Air Quality Sensor will be interfaced with the BeagleBone Black Development kit using I2C communication protocol whereas all the processing and decision making for the sensors will be executed on the Tiva board.

We also plan to log the sensor values on a remote PC by establishing a socket connection between the BeagleBone Black and PC. 

Use of sensors:

* Humidity Sensor: This sensor will be used to find the relative humidity of the environment the sensor is placed in. 

* Temperature Sensor: This sensor will be used to find the temperature. 

* Air Quality Sensor: This sensor will be used to find the air quality of the environment the sensor is placed in. This sensor outputs equivalent Carbon Dioxide in ppm and Total Volatile Organic Compounds in ppb. The sensor also gives access to raw values of Ethanol.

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
*  Air Quality Sensor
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
* Sensor Interfacing - BeagleBone Board using I2C
* FreeRTOS
* Communication Protocols - I2C, UART

# Shared Material [confirm]

N/A 

# Source Code Organization [to be done]
TBD: Modify the content below:

Buildroot Repository will be hosted at [Buildroot Respository](https://github.com/cu-ecen-5013/final-project-madhukararora)

Application code will be hosted in in a repository at [Application Repository](https://github.com/cu-ecen-5013/final-project-akshita-bhasin)

We request 1 additional repositories for application of Tiva FreeRTOS.

# Group Overview

(TBD HIGH LEVEL ROLE YET TO BE DISCUSSED AND WRITTEN)
## Team project members:

* Akshita Bhasin
* Madhukar Arora

# Schedule Page
[Project Schedule](https://github.com/cu-ecen-5013/final-project-akshita-bhasin/wiki/Schedule)