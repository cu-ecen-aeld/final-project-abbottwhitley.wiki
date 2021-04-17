# Overview
This page provide's an overview of Julian's contribution to the AESD Final Project

# Video Outline

See <TODO: insert link to video>

The video demonstrates:
* Item a
* Item b
* Item c

# Challenges
My most difficult challenge when implementing this project were:

* Managing a Buildroot development environment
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

* Connecting and mapping device drivers to Virtual Box


# Lessons Learned
The most important topics I learned from this project were:

* Lesson 1
* Lesson 2
* ...