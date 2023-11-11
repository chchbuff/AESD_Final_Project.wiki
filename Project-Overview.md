# Overview
### Goals

### Motivation
The motivation for this project is to learn and experiment with MQTT applications embedded in a Linux build.

### Block Diagram

# Target Build System
The Buildroot build system will be used for this project.

# Hardware Platform
The project uses two Raspberry Pi 3 Model B boards, one temperature sensor, and one pulse rate sensor interfaced through ADC. The two Raspberry Pi boards are acquired from the department. The temperature sensor is available with the team and the pulse rate sensor will be procured either from the department or will be ordered online.

# Open Source Projects Used
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

# Previously Discussed Content
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
* Raspberry Pi Client MQTT Application Buildroot build will be hosted [here](https://github.com/cu-ecen-aeld/final-project-ameyflash)
* Raspberry Pi Server MQTT Application Buildroot build will be hosted [here](https://github.com/cu-ecen-aeld/final-project-chchbuff)
* Implementation for interfacing sensors will be hosted [here](https://github.com/chchbuff/AESD_Final_Project)

# Group Overview
This project is being done in a group of 2.

## Team project members:
1. Chandana Challa <chch7974@colorado.edu>
   * Boot-up Raspberry Pi Server Application with Buildroot.
   * Interface temperature sensor.
   * Implement MQTT Server and transfer data.
2. Amey More <ammo6183@colorado.edu>
   * Boot-up Raspberry Pi Client Application with Buildroot.
   * Interface pulse rate sensor.
   * Implement MQTT Client and transfer data.

# Schedule Page
Project Schedule is [HERE](https://github.com/users/chchbuff/projects/3/views/1]).