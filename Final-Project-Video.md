# Overview
This page provides an overview of Comert's contribution to the AESD Final Project

# Video Outline
See [Final Project Demo Video](https://drive.google.com/file/d/1lOgR40hGYEes4WrEWtQQii-cwJ7CIPnk/view?usp=drive_link)

The video demonstrates:

* Overview of the project
* Challenges and Lessons learned
* Demo of the project

# Challenges
My most difficult challenge when implementing this project were:

* Yocto Configuration

I encountered an issue with the _.bb_ files and spent some time identifying the root cause. The problem was that the _do_compile_ and _do_install_ commands were being ignored. Upon investigation, I discovered that the bitbake command in my build script was incorrect. It was written as:
  _bitbake core-image-base_
However, it should have been:
  _bitbake core-image-log-proxy_

* Hardware Setup - WiFi

Configuring WiFi on the Pi02W board proved to be a challenge. Initially, I added a recipe for WiFi and attempted to install the _wpa_supplicant.conf_ file to _/etc_. However, this resulted in a conflict as Poky was also attempting to copy the same file, causing the issue. To resolve this, I removed the WiFi recipe and integrated my WiFi configuration into: _poky/meta/recipes-connectivity/wpa-supplicant/wpa_supplicant.conf-sane_

Additionally, to ensure wlan0 starts at boot, I appended the following line to /etc/network/interfaces: _auto wlan0


# Lessons Learned
The most important topics I learned from this project were:
* Configuring, building, and deploying the Yacto Image for an embedded hardware platform (Raspberry PI Zero 2 W)
* Setting up WiFi on the Raspberry Pi Zero 2 W with Yocto Image
* Inter-process communication with Unix Socket Datagram

# Acknowledgements
Thanks to Dan Walkes for this and the other two courses in the Advanced Embedded Linux Development Specialization.
Also, my thanks to all submitters and reviewers who dedicated significant effort to the course assignments and provided thoughtful reviews of the submissions.
