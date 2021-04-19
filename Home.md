# Project Overview
The intent of this project is to build a custom Linux distribution for Raspberry Pi 3 Model B+ and Raspberry Pi 4 using buildroot. The hardware implementation will incorporate a LABISTS Raspberry Pi 1080P 5 MP Camera Module with custom application software built on top of OpenCV for object detection in a home monitoring system. OpenCV will be utilized to determine when a person (or animal) enters a room, at which point the system will start video recording. Surveillance of the room will then continue until the object identified is no longer visible in the capture. This capability will provide additional functionality beyond that of a simple motion detector in that it will continue recording while the identified person remains in the room. Video captures will then be transmitted to a separate device for storage and playback.

## System Block Diagram
[![image-text](https://some.site/your-image.jpg)](https://some.site/your-link.html)
[![text](https://github.com/cu-ecen-5013/final-project-abbottwhitley/blob/master/images/SystemOverview.jpeg)](https://github.com/cu-ecen-5013/final-project-abbottwhitley/blob/master/images/SystemOverview.jpeg)

## Camera Module S/W Operation

![](https://github.com/cu-ecen-5013/final-project-abbottwhitley/blob/master/images/CameraModule.jpeg)

# Target Build System
This project will incorporate buildroot as the primary target build system

# Hardware Platform
[Raspberry Pi 4: System Client/Camera Module](https://www.amazon.com/Vilros-Raspberry-Complete-Transparent-Cooled/dp/B07VFCB192/ref=sr_1_2_sspa?keywords=raspberry+pi+4+kit&qid=1579180424&sr=8-2-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEzSFBNSEFDUDVRUVVRJmVuY3J5cHRlZElkPUEwMjA5NDY5RkkxVTAzREpTNkZJJmVuY3J5cHRlZEFkSWQ9QTA4NDMxNjM5N1hFQUZUM0s2WVgmd2lkZ2V0TmFtZT1zcF9hdGYmYWN0aW9uPWNsaWNrUmVkaXJlY3QmZG9Ob3RMb2dDbGljaz10cnVl)

[Raspberry Pi 3 Model B+: System Server Module](https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus/)

[LABISTS Raspberry Pi 1080P 5 MP Camera Module](https://www.amazon.com/LABISTS-Raspberry-Camera-Module-OV5647/dp/B084X8MZ9J)
# Open Source Projects Used
[OpenCV](https://opencv.org/)

[MQTT version 5.0/3.1.1 client class](https://pypi.org/project/paho-mqtt/)

[Raspberry Pi Driver for Camera Module](https://www.raspberrypi.org/documentation/raspbian/applications/camera.md)


# Previously Discussed Content
### Development and cross compilation of a custom Linux distribution using Buildroot
### System Programming Concepts
* File I/O
* Processes and Daemons
* Inter-Process Communication (IPC) Mechanisms
* Signals and Interrupts 
* Threading & Synchronization
* Time related functions

# New Content
Setting up Buildroot for Raspberrypi 3 and 4

Addition of custom SW packages to buildroot

Peripheral interface (Camera Module)

Object Detection and Image processing using OpenCV

MQTT client-server communication 

# Shared Material 
The following shared class resource will be harnessed to help with development.

* Modified Buildroot build.sh, save_config.sh, and shared.sh scripts
 
* [OpenCV in Buildroot](https://github.com/cu-ecen-5013/final-project-chwe3468/wiki/OpenCV-in-Buildroot)

* [Buildroot Wifi Configuration](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Wifi-Configuration)

* [MQTT Python Example](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/MQTT-Python-Example)
# Source Code Organization
[Buildroot source repository (Server)](https://github.com/cu-ecen-5013/final-project-abbottwhitley)

[Buildroot source repository (Client)](https://github.com/cu-ecen-5013/final-project-abbottwhitley)

[Application software (OpenCV Application code, client/server app, and scripts)](https://github.com/cu-ecen-5013/opencv-monitoring-system) 

# Group Overview
N/A

# Team Project Members
Julian Abbott-Whitley

# Schedule Page
[Project Schedule Page](https://github.com/cu-ecen-5013/final-project-abbottwhitley/wiki/Project-Schedule)


