# Log Proxy

## Overview

The goal of this project is to implement a log proxy daemon which will receive log messages from multiple processes running in the user space, through IPC. The log proxy shall;
* relay the log messages to a log monitoring application at a configurable IP address, in UDP packets; 
* store the log messages in local files (path/file_name: /tmp/log_current);
* archive log file when size exceeds LOG_FILE_MAX_SIZE (0x3FFFF), (archive file: /tmp/all_logs).

The application shall read the following parameters from the configuration file (/etc/log-proxy/log.conf) at start-up:
* Log Enable/Disable
* Log File Write Enable/Disable
* Remote IP address

A user space test application (log-client) shall also be developed for verification.

## Use Cases

![image](https://github.com/user-attachments/assets/62e273de-d556-461a-b7c1-af41f417d6fe)

## Architecture

![image](https://github.com/user-attachments/assets/807243ac-e866-47e3-94b2-67693acf29d7)

![image](https://github.com/user-attachments/assets/baba6c1d-a5c7-4c90-9917-0cc7594ac08b)

## Motivation

Log messages are used for monitoring the status of embedded systems. They are crucial for determining the root causes of failures during development and after deployment in the field. For remote systems, it is sometimes very difficult to gather the log files. In fail-safe applications, real-time monitoring of log data, which may include alarm information, may be necessary or even mandatory. For devices with an Ethernet port, such an application can be used to collect the log data.

# Target Build System

The target build system shall be Yocto (Kirkstone).

# Hardware Platform

Hardware platform shall be Raspberry Pi Zero 2 w.

[Raspberry Pi Setup](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki)

# Open Source Projects Used

* Yocto base platform packages.
* The [dropbear](https://matt.ucc.asn.au/dropbear/dropbear.html) package

# Previously Discussed Content

The project shall be based on the Assignment 7 Part 2 Yocto implementation.

* Integration of the Yocto build system
* Development of Linux userspace applications
* Creating a userspace network connection in Linux
* Linux file handling

No content covered in previous assignments, lectures, or book sections shall be used with this project.

# New Content

The course content shall be extended in the following context:

* Inter-Process Communication

# Source Code Organization

Yocto Repository will be hosted at (https://github.com/cu-ecen-aeld/final-project-comerts)

Application code will be hosted at (https://github.com/comerts/log-proxy)

Test code will be hosted at (https://github.com/comerts/log-client)

# Team

comerts

# Schedule Page

The project schedule is [here](https://github.com/users/comerts/projects/5/views/1).

# Future Work

Security concepts like encription and decription of the log messages, and TCP / TLS can be subjects for future work.

