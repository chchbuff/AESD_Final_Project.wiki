# Overview
This project aim is to build a Health Monitoring system which will be used to track the health status of an individual in an regular day-to-day life and report the health data to the device (ex: mobile phone) which can be used to analyze health condition and alert the individual or subscribed users (like family members). Another application use-case is to track the health status of the patient in the hospital and report data to server like doctors device or hospital staff and alert the hospital staff members above patient condition.
In this project, we will be gathering the temperature and heart rate measurements from one device and communicating them to a central device. The central device will keep track of the data sent and log the sensor data to console.

### Goals
* Build custom Linux images for Raspberry Pi hardware.
* Develop MQTT client and server applications.
* Integration of MQTT applications with Linux build.
* Interfacing sensors and exploring device drivers required for different interfaces.

### Motivation
The motivation for this project is to learn and develop a custom Linux build with MQTT applications. We aim to explore communication protocols in Linux build and transfer data with the help of interfaced sensors. This will help us develop a deeper understanding of MQTT applications.

### Block Diagram
![](https://github.com/chchbuff/AESD_Final_Project/blob/main/images/project_block_diagram.png)

# Target Build System
The Buildroot build system will be used for this project.

# Hardware Platform
The project uses two Raspberry Pi 3 Model B boards, one temperature sensor, and one pulse rate sensor interfaced through ADC. The two Raspberry Pi boards are acquired from the department. The temperature sensor is available with the team and the pulse rate sensor will be procured either from the department or will be ordered online.

# Open Source Projects Used
* [MQTT](https://eclipse.dev/paho/)
* [TMP102](https://www.ti.com/product/TMP102)

# Previously Discussed Content
* [Buildroot-base](https://github.com/cu-ecen-aeld/buildroot-assignments-base) - Creating Buildroot build as used for assignment 4 & 5.
* Using Character driver concepts for interacting with devices.
* Timer and Scripting Concepts.

# New Content
* Customizing Buildroot images for Raspberry Pi.
* Interfacing sensors.
* Developing MQTT applications.
* I2C Driver.
* SPI Driver.

# Shared Material
Not Applicable

# Source Code Organization
* Raspberry Pi Client MQTT Application Buildroot build will be hosted [here](https://github.com/cu-ecen-aeld/final-project-ameyflash)
* Raspberry Pi Server MQTT Application Buildroot build will be hosted [here](https://github.com/cu-ecen-aeld/final-project-chchbuff)
* Implementation for interfacing sensors will be hosted [here](https://github.com/chchbuff/AESD_Final_Project)

# Group Overview
This project is being done in a group of 2.

## Team project members:
1. Chandana Challa (chch7974@colorado.edu) - Embedded Firmware Engineer
   * Boot-up Raspberry Pi Server Application with Buildroot.
   * Interface temperature sensor.
   * Implement MQTT Server and display sensor data.
2. Amey More (ammo6183@colorado.edu) - Embedded Firmware Engineer
   * Boot-up Raspberry Pi Client Application with Buildroot.
   * Interface pulse rate sensor.
   * Implement MQTT Client and transfer data.

# Schedule Page
Project Schedule is [HERE](https://github.com/users/chchbuff/projects/3/views/1]).

# Student Video Demos
- Chandana Challa demo video wiki page is [HERE](https://github.com/chchbuff/AESD_Final_Project/wiki/Chandana-Challa's-Final-Project-Video).
- Amey More demo video wiki page is [HERE](https://github.com/chchbuff/AESD_Final_Project/wiki/Amey-More's-Final-Project-Video).