# Overview

This page provides an overview of Thomas Ames' ECEA5307/AESD Final Project, _Automated Soil Monitoring and Watering_

# Video Outline

See [Automated Soil Monitoring and Watering Video](https://youtu.be/C7nA9vqZJf0). Once again, this was a solo project, so I completed all the work shown in this video.

The video demonstrates:

* The hardware setup, consisting of:
    * Raspberry Pi 3B+
    * Capacitive I2C soil moisture sensor (connected to GPIO2/SDA and GPIO3/SCL)
    * Small 3VDC submersible pump and tubing
    * Breadboarded motor control utilizing an N-channel MOSFET rated at 100V/17A and a 1N5393 flyback diode, driven by GPIO17
    * Container of water
    * Plant to keep alive
* Turning the pump on and off by writing to GPIO17 or sending a SIGUSR1 signal to the soil-monitor process
* Logging output and corresponding MQTT messages

## Challenges

My most difficult challenge when implementing this project were:

* I2C turned out to be much more complicated than I expected, and my work on the soil moisture sensor driver involved much trial and error and experimentation. A "proper" I2C driver has probe and remove routines and can dynamically identify devices on the I2C bus and determine their addresses. Instead, I simplified the process by creating a "dummy" device at a fixed address in the driver's init routine. While appropriate for a proof-of-concept, a production driver should use the proper probe process.
* The Adafruit I2C soil moisture driver was not well documented. Adafruit assumes you will be using their Python libraries. Obviously, this won't work for a Linux kernel driver. However, I was able to use their libraries to figure out how to access the sensor and determine its register map.
* I had several issues with the pump I used, requiring a lot of experimentation to get it working right. While it was self-priming, the discharge hose drained out if the water supply was lower than the plant, requiring longer run times to re-prime at each cycle. If the water supply was higher then the plant, it would continue syphoning after the power was shut off, over-watering the plant. Additionally, I needed to spend some time tweaking the run time and voltage supplied to the pump to reduce the flow rate. This was relatively easy, as I used a variable DC supply to power the pump independently of the Raspberry Pi, making it easy to control the pump speed/power.
* It took me a several hours to figure out how to configure and build QEMU correctly and get network emulation and the serial console working properly ([documented here](https://github.com/cu-ecen-aeld/final-project-tham7107/wiki/Building-QEMU)). I had to dig into the workings of device trees to figure this out.

## Lessons Learned

The most important topics I learned from this project were:

* When working on an IoT system, interfacing to the "real world" often has unexpected challenges. For example, to solve some of my pump issues in a future revision of the project, I would include a check valve between the pump and the discharge hose and place the water supply below the plant. This would prevent the discharge hose from draining back into the water tank and requiring re-priming at each cycle.
* Sometimes "simpler is better" - originally I was planning to try to figure out how much of a moisture increase a unit of run time would cause, and optimize the run time for subsequent runs. This turned out to be overly complex and error-prone, and not necessary.
* In order to get the serial console working under QEMU, I spent some time digging into device tree blobs and using dtc (the device tree compiler) to convert dts (device tree source) to dtb (device tree blobs) and also dtb to dts, which gave me more understanding of device trees in general.
* Most importantly, the project gave me more experience with buildroot by doing it "on my own" vs following step-by-step instructions. I also learned a great deal about building I2C drivers under Linux. As I expect to be using buildroot and I2C in a future project, this has been a great experience at improving my skill set.