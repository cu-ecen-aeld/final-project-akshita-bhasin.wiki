# Overview

This page provide's an overview of Akshita Bhasin's contribution to the AESD Final Project [**Smart Environmental Monitoring System**](https://github.com/cu-ecen-5013/final-project-akshita-bhasin/wiki)

# Video Outline
See [My Video Demonstration](https://github.com/cu-ecen-5013/final-project-akshita-bhasin/wiki/Akshita's-Final-Project-Video)

The video demonstrates:
* TMP102 using I2C
* Communication between the BBB running custom Linux and Tiva running FreeRTOS
* Actuators interfaced via GPIO
* Implementation of message queues
* Implementation of shared memory

## Challenges
My most difficult challenge when implementing this project were:
* UART setup on the Beagle Black running Buildroot, due to a different buildroot version.
* Interboard communication using UART. Junk values were received when testing, and had to be fixed by doing a timing analysis on both boards.
* Learning about the device tree overlay when setting up the UART and I2C pins.
* Inter-process communication, and managing tasks using Shared memory.

## Lessons Learned
The most important topics I learned from this project were:
* Setting up Buildroot on the Beaglebone Black
* Use of patches to modify the device tree overlay to test different peripherals
* Interboard communication using UART
* Interprocess communication using Message Queues
* Interprocess communication using Shared Memory
