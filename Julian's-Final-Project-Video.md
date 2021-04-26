# Overview
This page provide's an overview of Julian's contribution to the AESD Final Project

# Video Outline

See <TODO: insert link to video>

The video demonstrates:
* Item a
* Item b
* Item c

# Challenges
Below are some of the more challenging road blocks that were encountered through out this project.

### Buildroot development environment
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

* OpenCV Application Development
    * Multi-thread application development
    * IPC using stream socket
    * Working with the OpenCV API
    * Working with large data sets (image and video frames) 
   
* GUI interface development
    * Socket communication between C/C++ video server and Python/HTML client
    
* Connecting and mapping device drivers to Virtual Box
    Had issues connecting the Webcam to virtual box initially but eventually this turned into a fairly seamless effort. 

# Lessons Learned
This project provided a great opportunity to reinforce and expand upon topics studied throughout this semester while taking opportunities to incorporate some new topics. The list below summarizes some of the major topics that were utilized throughout this final project.   

* Additional experience working with Buildroot and managing packages
* Threads:
  * Multi-Threaded application development

* Sockets:
  * Work managing multiple connections
  * Management of communication between processes
    * Image Data transfer 
    * SIGPIPE
    * Polling

* SIGNALS
*Time related functions