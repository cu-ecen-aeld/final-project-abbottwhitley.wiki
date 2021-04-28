# Overview
This page provide's an overview of Julian's contribution to the AESD Final Project

# Video Outline

[Google Drive Video Link](https://drive.google.com/file/d/1Xreme-n9IdcH0SuetxeZ1f99pEXCcmGw/view?usp=sharing)

This video will discuss both the system level design as well as some detail specific aspects of the software application. 

Topics covered:
* System hardware and software overview
* Discussion of OpenCV multi-threaded video streaming application development 
* Python / Flask Web Server
* Use of OpenCV Face detection for control of video recording
* Graphical User Interface and General operation of the OpenCV home monitoring system

# Challenges
Below are some of the more challenging road blocks that were encountered through out this project.

### Buildroot development environment
> Several challenges were encountered while trying to setup and manage the Buildroot environment. Below is a brief summary of a few items that created longer than expected delays in development.
* Managing and rebuilding Buildroot
  * Cleaning the buildroot target directory (not recommended):

      ```
      $ rm -rf output/target
      $ find output/ -name ".stamp_target_installed" |xargs rm -rf 
      ```
      [https://stackoverflow.com/questions/47320800/how-to-clean-only-target-in-buildroot](https://stackoverflow.com/questions/47320800/how-to-clean-only-target-in-buildroot)
    * Unintended result: Select libraries weren't included in consecutive rebuilds 

* Adding packages and dependencies to Buildroot
    * OpenCV Libraries and Dependencies
    * libgtk2

### OpenCV Application Development

> Working with the OpenCV library presented several additional challenges. 


* Multi-thread application development
* IPC using stream socket
* Working with the OpenCV API
* Working with large data sets (image and video frames) 
* Data transfer of large data sets over IPC
   
### GUI interface development

> The intent of this project seeked to provide an easily accessible graphical interface capable of providing limited control of the system to the end user. This interface would also provide the user with the ability to view the current operation of the monitoring system. To provide this interface, a web client was developed using Python and Flask as the server side application. The user side interface was developed using an HTML webpage with some built in Javascript and JQuery.  

* Socket communication between C/C++ video server and Python/HTML client
* Python and Flask
* HTML, Java Script, and JQuery
    

# Lessons Learned
> This project provided a great opportunity to reinforce and expand upon topics studied throughout the course of this semester while taking opportunities to incorporate some new topics. The list below summarizes some of the major areas of emphasis in this final project.   

* Additional experience working with Buildroot and managing packages
* Multi-Threaded application development
* Sockets:
  * Work managing multiple connections
  * Management of communication between processes
    * Image Data transfer 
    * SIGPIPE
    * Polling

* SIGNALS
* Time related functions

# Future Work
* Update file write functionality
    * Video files are currently time stamped and closed properly, but there is safeguard for power outage 
    * Write data to hard drive. Video feeds currently write to /tmp directory
* Incorporate MQTT notifications. 
    * MQTT functionality was tested in an isolated setup but wasn't incorporated in the final build

