# Overview

This page provides an overview of Thomas Ames' ECEA5307/AESD Final Project, _Automated Soil Monitoring and Watering_

# Video Outline

See <TODO: insert link to video>

The video demonstrates:

* The hardware setup, consisting of:
    * Raspberry Pi 3B+
    * Capacitive I2C soil moisture sensor (connected to GPIO2/3)
    * Small 3VDC submersible pump and tubing
    * Breadboarded motor control utilizing an N-channel MOSFET rated at 100V/17A and a 1N5393 flyback diode, driven by GPIO17
    * Container of water
    * Plant to keep alive
* Turning the pump on and off by writing to GPIO17 or sending a SIGUSR1 signal to the soil-monitor process
* Logging output and corresponding MQTT messages

## Challenges

My most difficult challenge when implementing this project were:

* Documentation on I2C
* Mechanical issues around the pump - priming, syphoning, run time and voltage
* QEMU build - figuring out what to add (see - link to doc)

## Lessons Learned

The most important topics I learned from this project were:

* Lesson 1
* Lesson 2
* ...


