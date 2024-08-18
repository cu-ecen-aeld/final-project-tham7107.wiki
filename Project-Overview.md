# Overview

Have you ever gone on vacation and come home to a collection of dead
houseplants? For people who travel a lot for work or pleasure, keeping
that favorite plant alive can be tricky. While automatic watering
systems exist, most are timer-based and have no feedback system to let
you know if you are over- or under-watering. You need to spend time
figuring out how often to run a water cycle, how long the pumps need
to run, etc.

This automated plant watering system will use a soil moisture sensor
to read the moisture level in the soil and periodically drive a pump
to keep the soil at an appropriate moisture level. This eliminates
many of the issues with timer-based systems, allowing watering to take
into account seasonal needs, increasing demands as the plant grows,
etc.

The system includes an I2C-based capacitive soil moisture sensor, a small
DC submersible pump, and a Raspberry Pi for monitoring and
control. Additionally, the system will use MQTT to publish status
messages to a message broker to allow user monitoring of moisture
levels and watering cycles.

![System Block Diagram](https://github.com/cu-ecen-aeld/final-project-tham7107/blob/main/img/block_diagram_small.png?raw=true)

# Target Build System
This project will use buildroot for 64bit ARM (aarch64).

# Hardware Platform
This project will be implemented on a Raspberry Pi 3B+, $35 ([Adafruit P/N 3775](https://www.adafruit.com/product/3775), [Dig-Key P/N 2648-SC0073-ND](https://www.digikey.com/en/products/detail/raspberry-pi/SC0073/8571724))

Additional hardware used:

- Capacitive soil moisture sensor, $7.50 ([Adafruit P/N 4026](https://www.adafruit.com/product/4026), [Dig-Key P/N 1528-2753-ND](https://www.digikey.com/en/products/detail/adafruit-industries-llc/4026/9745252))
- 4-pin female JST PH to 4x 0.1" female wires, to connect soil sensor to Pi headers, $1.50 ([Adafruit P/N 3950](https://www.adafruit.com/product/3950), [Dig-Key P/N 1528-2750-ND](https://www.digikey.com/en/products/detail/adafruit-industries-llc/3950/9745249))
- A small 3VDC submersible pump, $2.95 ([Adafruit P/N 4547](https://www.adafruit.com/product/4547), [Dig-Key P/N 1528-4547-ND](https://www.digikey.com/en/products/detail/adafruit-industries-llc/4547/11627730))
- PVC tubing, 6mm ID, 1 meter, $1.50 ([Adafruit P/N 4545](https://www.adafruit.com/product/4545), [Dig-Key P/N 1528-4545-ND](https://www.digikey.com/en/products/detail/adafruit-industries-llc/4545/11627733))

I will source this hardware myself, either from Adafruit or Digi-Key (pricing is identical). Prices listed are current as of July 2024.

Additionally, initial development of the framework of the driver will be done under QEMU to speed up iteration and testing.

# Open Source Projects Used
In addition to the buildroot platform, this project will use the [I2C subsystem](https://docs.kernel.org/i2c/index.html) to read the moisture level and GPIO subsystem to turn the pump on/off. Additionally, we will use the [Paho-MQTT client](https://eclipse.dev/paho/index.php?page=downloads.php) for C to publish MQTT messages. Also, dropbear will be included in the system for remote SSH/SCP/SFTP access during testing and development. Since no hardware real-time clock exists on the RPi, NTPd will be used to keep the RPi time-of-day clock in sync for accurate times in the system log. Finally, the i2c-tools package will be used for i2c debugging.

# Previously Discussed Content
I will not be using the aesdsocket or aesdchar components, or other prior AESD class work from ECEA 5305-5307. I will write a simple char device driver, built on the [I2C subsystem](https://docs.kernel.org/i2c/index.html) to read soil moisture values.

# New Content
The lectures in week 2 discuss MQTT. This project will publish MQTT messages to the public test broker service at tcp://broker.mqtt.cool:1883 (not mqtt.eclipseprojects.io:1883, as previously thought, since tcp://broker.mqtt.cool:1883 includes a web-based test client at https://testclient-cloud.mqtt.cool/). Additionally, we will use the GPIO control in sysfs, which has not been covered in class.

# Shared Material
ECEA 5348 - *M2M & IoT Interface Design & Protocols for Embedded Systems* had an MQTT programming assignment, which I implemented in Python with the Paho-MQTT client. I will use a similar implementation of the Paho-MQTT C client, but I will re-do the implementation in C.

# Source Code Organization
The primary repository for this project will be https://github.com/cu-ecen-aeld/final-project-tham7107

The buildroot repository will be hosted at https://git.busybox.net/buildroot/. This project will use the latest stable branch, 2024.05.x. Buildroot will be added to the primary repository as a submodule.

The driver for the soil sensor and the application for the soil moisture monitor will be hosted at: https://github.com/tham7107/soil-monitor

Like the buildroot repository, the driver and application repository will be added to the primary repository as submodules.

# Group Overview
N/A (individual project)

# Team project members

Since this is an individual project, the only team member is myself, Thomas Ames.

# Schedule Page
[Project schedule page](https://github.com/users/tham7107/projects/1/views/1?groupedBy%5BcolumnId%5D=122413218)

# Student Video Demos
[Thomas Ames final project video page](https://github.com/cu-ecen-aeld/final-project-tham7107/wiki/Thomas-Ames-Final-Project-Video)