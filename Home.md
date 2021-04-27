# Project Overview
The intent of this project is to build a custom Linux distribution for Raspberry using Buildroot that will interface with a Webcam to create a simple home surveillance system. The hardware implementation will consist of 2 Raspberry PIs (Model 4B)  and a Logitech C270 HD Webcam. Custom application software built on top of OpenCV will be used for Face Detection in a home monitoring system to identify individuals in the video feed. OpenCV will be utilized to determine when a person enters a room, at which point the system will start the video recording. Surveillance of the room will then continue until the individual identified is no longer visible in the capture, at which point a ten second timer will be set to end the video recording if a person is not detected before the timer expires. This capability will provide additional functionality beyond that of a simple motion detector in that it will continue recording while the identified person remains in the room. 

## System Block Diagrams

[![text](https://github.com/cu-ecen-5013/final-project-abbottwhitley/blob/master/images/AESD%20Spring%202021%20-%20H_W%20System%20Overview.jpeg)](https://github.com/cu-ecen-5013/final-project-abbottwhitley/blob/master/images/AESD%20Spring%202021%20-%20H_W%20System%20Overview.jpeg)

[![text](https://github.com/cu-ecen-5013/final-project-abbottwhitley/blob/master/images/AESD%20Spring%202021%20-%20S_W%20System_Overview.jpeg)](https://github.com/cu-ecen-5013/final-project-abbottwhitley/blob/master/images/AESD%20Spring%202021%20-%20S_W%20System_Overview.jpeg)

## Detail Software Flow Chart

[![text](https://github.com/cu-ecen-5013/final-project-abbottwhitley/blob/master/images/AESD%20Spring%202021%20-%20SW%20Detail%20Flow%20Chart.jpeg)](https://github.com/cu-ecen-5013/final-project-abbottwhitley/blob/master/images/AESD%20Spring%202021%20-%20SW%20Detail%20Flow%20Chart.jpeg)



# Target Build System
This project will incorporate buildroot as the primary target build system

# Hardware Platform
[Raspberry Pi 4: System Client/Camera Module](https://www.amazon.com/Vilros-Raspberry-Complete-Transparent-Cooled/dp/B07VFCB192/ref=sr_1_2_sspa?keywords=raspberry+pi+4+kit&qid=1579180424&sr=8-2-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEzSFBNSEFDUDVRUVVRJmVuY3J5cHRlZElkPUEwMjA5NDY5RkkxVTAzREpTNkZJJmVuY3J5cHRlZEFkSWQ9QTA4NDMxNjM5N1hFQUZUM0s2WVgmd2lkZ2V0TmFtZT1zcF9hdGYmYWN0aW9uPWNsaWNrUmVkaXJlY3QmZG9Ob3RMb2dDbGljaz10cnVl)

[Raspberry Pi 3 Model B+: System Server Module](https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus/)

[LABISTS Raspberry Pi 1080P 5 MP Camera Module](https://www.amazon.com/LABISTS-Raspberry-Camera-Module-OV5647/dp/B084X8MZ9J)
# Open Source Projects Used
[OpenCV](https://opencv.org/)

[Raspberry Pi Driver for Camera Module](https://www.raspberrypi.org/documentation/raspbian/applications/camera.md)


# Previously Discussed Content
### Development and cross compilation of a custom Linux distribution using Buildroot
### System Programming Concepts
* AED Build scripts
* File I/O (primarily managed by OpenCV)
* Processes and Daemons
* Inter-Process Communication (IPC) Mechanisms
* Signals and Threading 
* Time related functions

# New Content
Setting up Buildroot for Raspberrypi 4

Buildroot WiFi connectivity and networking

Addition of custom SW packages to Buildroot

Peripheral interface (Camera Module)

Object Detection and Image processing using OpenCV


# Shared Material 
The following shared class resource will be harnessed to help with development.

* Modified Buildroot build.sh, save_config.sh, and shared.sh scripts
 
* [OpenCV in Buildroot](https://github.com/cu-ecen-5013/final-project-chwe3468/wiki/OpenCV-in-Buildroot)

* [Buildroot Wifi Configuration](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Wifi-Configuration)

# Source Code Organization
[Buildroot source repository](https://github.com/cu-ecen-5013/final-project-abbottwhitley)

[Application software (OpenCV Application code, Video server application, and scripts)](https://github.com/cu-ecen-5013/opencv-monitoring-system) 


# Team Project Members
Julian Abbott-Whitley

# Schedule Page
[Project Schedule Page](https://github.com/cu-ecen-5013/final-project-abbottwhitley/wiki/Project-Schedule)


