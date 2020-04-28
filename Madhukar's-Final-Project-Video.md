# Overview
This page provides an overview of Madhukar's contribution to the AESD Final Project (Spring 2020) - Smart Environment Monitoring System.

# Video Outline

Click on the [link](https://drive.google.com/file/d/1m51vVyqJFlsLjqJvvUnI1IgVlKY5g098/view?usp=sharing) to view the video: 

The video demonstrates:
* Inter-Board Communication between Beagle Bone Black and Texas Instruments TIVA Board.
* Interfacing the Ambient Light Sensor with Beagle Bone Black.
* Using socket communication to log data on the client side.

# Challenges

Challenges faced during the course of the project:
* While interfacing the sensors (humidity and ambient light sensor) using I2C on the Beagle Bone, I faced a challenge of how to write/read data from the sensor. 
* Testing UART Loop Back on TIVA, and then communicating between two TIVA Boards. 
* Figuring out how Server-Client communication takes place in final integration.  

# Lessons Learned

* UART Communication Setup on TIVA and Loop Back.
* Inter-Board Communication using UART.
* Interfacing Peripherals with BeagleBone Black.
* Using Mutex and Semaphores in FreeRTOS.  

