## Overview
_TBD: Add your project overview, including goals and motivation. Include at least one block diagram showing all hardware components and interactions._

The goal of this project is to implement a log proxy daemon which will receive log messages from multiple processes running in the user space, through IPC. The log proxy shall relay the log messages to a log monitoring application at a configurable IP address, in UDP packets.

The application shall read the following parameters from the configuration file log.conf at start-up:
* Remote IP address 

## Motivation



# Target Build System

The target build system shall be Yocto.

# Hardware Platform

Hardware platform shall be Raspberry Pi Zero 2 w.

[Raspberry Pi Setup](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki)

# Open Source Projects Used

I do not plan to use any open source project other than the Yocto base platform packages.

# Previously Discussed Content

The project shall be based on the Assignment 7 Part 2 Yocto implementation.

# Source Code Organization

Yocto Repository will be hosted at (https://github.com/cu-ecen-aeld/final-project-comerts)

Application code will be hosted in a repository at (https://github.com/comerts/log-proxy)

# Schedule Page

TBD: Include link to shared schedule wiki page below.

