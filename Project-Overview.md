<font color="red">TBD: Fill in all sections below, Writing "N/A" if a section is not applicable to your project.</font>

# Overview
TBD: Add your project overview, including goals and motivation.
Include at least one block diagram showing all hardware components and interactions.

# Target Build System
This project will use buildroot for 32bit RISC-V.

# Hardware Platform
This section will consist of three parts.  First, we
will address the hardware board used (Terasic DE10-Lite) and the
discrete components on the board used by the project.  Secondly, we
will discuss hardware implemented inside the FPGA.  Finally, we will
discuss additional hardware (eg, SD-card, sensors) connected to the board.

## Hardware Board and Discrete On-Board Components

This project will be implemented on a [Terasic DE10-Lite FPGA evaluation
board](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=1021).
The DE10-Lite is built around an Intel (formerly Altera) MAX 10
10M50DAF484C7G FPGA. Students who took the *FPGA Design for Embedded
Systems* Specialization (ECEA 5360-5363) will recognize this board as
the one used in that specialization.

As of this writing (December, 2023), it is available in the USA from
several sources, including [DigiKey (p/n
P0466-ND)](https://www.digikey.com/en/products/detail/terasic-inc./P0466/6230089)
and [Mouser (p/n
993-P0466)](https://www.mouser.com/ProductDetail/Terasic-Technologies/P0466?qs=oIMkNKxjiKXl3dbisXV%252BjA%3D%3D)
for $144+shipping, and also direct from Terasic for $140 (academic
price $82)+shipping.

Several onboard components will be used for this project:

- MAX 10 10M50DAF484C7G FPGA will implement the 32-bit RISC-V CPU
(rv32i), SDRAM controller, 2 UARTS (console and PPP interface), and
miscellaneous logic.
- 64MB SDRAM (32Mx16)
- Digital I/O pins on the 2x20 GPIO header and Arduino header for UART,
SD card, and other add-on hardware (see [Additional Off-Board Hardware](#additional-off-board-hardware), below)
- Analog input pins on the Arduino header connect to the FPGA's
analog-to-digital converter.  The thermistor circuit will be connected
to these pins, and read via the ADC to read temperature.
- Button 0 - reset
- 6 7-segment LED's, 10 single LED's, and switches for miscellaneous
debugging.

Two pictures from the [DE10-Lite User Manual](https://www.terasic.com.tw/cgi-bin/page/archive_download.pl?Language=English&No=1021&FID=a13a2782811152b477e60203d34b1baa) are attached below for reference.

![DE10-Lite top view](https://github.com/cu-ecen-aeld/final-project-tham7107/blob/main/img/DE10-Lite-top-view.png?raw=true)

![DE10-Lite block diagram](https://github.com/cu-ecen-aeld/final-project-tham7107/blob/main/img/DE10-Lite-block-diagram.png?raw=true)

## Hardware implemented in the FPGA

TBD

## Additional Off-Board Hardware

TBD

TBD: Mention hardware platform you plan to use.  Include additional detail about how you plan to support with your build platform, including links to relevant documentation, if not in the list of currently [Supported Hardware](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms).

TBD: Mention the number and type of boards you would like to borrow from the department for your project or if you plan to source the hardware yourself.

# Open Source Projects Used
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

# Previously Discussed Content
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Group Overview
TBD: Fill in this section for group projects, delete it for individual projects

## Team project members:

TBD: list members.  List high level role in the project for each member

# Schedule Page
TBD: Include link to shared schedule wiki page below.
