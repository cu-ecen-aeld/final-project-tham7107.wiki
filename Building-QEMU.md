# Notes on building QEMU with Raspberry Pi 3B+ emulation

The version of `qemu-system-aarch64` installed by `apt install` on
Ubuntu 20.04.6 is 4.2.1. This version has very limited Raspberry Pi
support (having `-machine` options for raspi2 and raspi3 only). The
latest stable version as of July 22, 2024 is 9.0.2, which has full
support for many Pi models, including the 3B and 3B+. Since we are
using a Raspberry Pi 3B+ for this project, it makes sense to build and
use this version of QEMU for initial driver development in the final
project.

This document contains notes for configuring, building, and running
QEMU with RPi 3B+ emulation.

# Miscellaneous helpful links
<https://www.reddit.com/r/qemu_kvm/comments/10my3rq/guides_to_emulate_a_raspberry_pi_os_buster/>

<https://github.com/KhalilOuali/Raspbian-Bullseye-with-QEMU>

# Submodule installation

I added QEMU as a submodule in the final project repository using the
command:

`git submodule add -b stable-9.0 https://gitlab.com/qemu-project/qemu`

This uses the 9.0.x stable branch.

# Prerequisites

First install prerequisites for QEMU build:

`sudo apt install ninja-build libslirp-dev libpixman-1-dev libgtk-3-dev`

`libslirp-dev` is needed for to prevent the error "user backend not
compiled into this binary" when running QEMU with networking. See:

<https://stackoverflow.com/questions/75641274/network-backend-user-is-not-compiled-into-this-binary>

# Configure and build

```
cd <repository-base>/qemu
./configure --disable-docs --enable-gtk
make qemu-system-aarch64
```

`--disable-docs` removes the build requirements for python3-sphinx and
sphinx-rtd-theme, but even with them the configure will fail with an
error similar to the following:

``../docs/meson.build:13:19: ERROR: Command `/usr/bin/env CONFDIR=etc/qemu /home/tga/qemu-9.0.1/build/pyvenv/bin/sphinx-build -q --version` failed with status 1.``

The solution is to skip building the docs entirely with `--disable-docs`

The output executable will be in `<repository-base>/qemu/build/qemu-system-aarch64.`

# Enabling the serial console in QEMU

To enable serial console support in QEMU, disable Bluetooth and enable
serial port 0.  Boot Raspberry Pi Bookworm (Debian 12) in
qemu-system-aarch64 and make a new DTB with BT disabled and serial 0
enabled.

Execute these commands on the Pi after booting. The resulting file,
`bcm2710-rpi-3-b-plus-no-bt-w-uart0.dtb` is the new DTB needed when
starting QEMU.

```
# Compile a customized DTB
cp /boot/firmware/bcm2710-rpi-3-b-plus.dtb bcm2710-rpi-3-b-plus-no-bt-w-uart0.dtb
# (dtparam=uart0=on)
dtmerge bcm2710-rpi-3-b-plus-no-bt-w-uart0.dtb merged.dtb - uart0=on
mv merged.dtb bcm2710-rpi-3-b-plus-no-bt-w-uart0.dtb
# (dtoverlay=disable-bt)
dtmerge bcm2710-rpi-3-b-plus-no-bt-w-uart0.dtb merged.dtb /boot/firmware/overlays/disable-bt.dtbo
mv merged.dtb bcm2710-rpi-3-b-plus-no-bt-w-uart0.dtb
```

See <https://forums.raspberrypi.com/viewtopic.php?t=361643>

# Running QEMU

From the repository base directory, run QEMU with:

```
qemu-img resize -f raw buildroot/output/images/sdcard.img 2G
qemu/build/qemu-system-aarch64 \
    -echr 0x1c -M raspi3b -m 1G -nographic \
    -kernel buildroot/output/images/Image \
    -dtb bcm2710-rpi-3-b-plus-no-bt-w-uart0.dtb \
    -append "rootwait root=/dev/mmcblk0p2 console=ttyAMA0" \
    -drive file=buildroot/output/images/sdcard.img,if=sd,format=raw \
    -device usb-net,netdev=usbnet0 \
    -netdev user,id=usbnet0,hostfwd=tcp::10022-:22,hostfwd=tcp::9000-:9000
```

The size of the SD card image, `buildroot/output/images/sdcard.img`, MUST be a power of 2 or QEMU will fail with a message such as:
```
qemu-system-aarch64: Invalid SD card size: 152 MiB
SD card size has to be a power of 2, e.g. 256 MiB.
You can resize disk images with 'qemu-img resize <imagefile> <new-size>'
```
`sdcard.img` is a sparse file. It is safe to resize it to an arbitrary large size with qemu-img, which will retain "sparseness" so no additional disk space will be used.  For example, a minimal buildroot build may create a 153MB sparse file, with only 56MB of disk space actually used. Increasing to 2GB (or larger; well beyond what is needed) will not use any additional disk space. In the example below, we resize the sdcard image from 153MB to 2GB, but still use only 56MB of disk space after the resize.
```
$ ls -shl ./buildroot/output/images/sdcard.img
56M -rw-r--r-- 1 tga tga 153M Jul 23 16:30 ./buildroot/output/images/sdcard.img
$ qemu-img resize -f raw buildroot/output/images/sdcard.img 2G
Image resized.
$ ls -shl ./buildroot/output/images/sdcard.img
56M -rw-r--r-- 1 tga tga 2.0G Jul 23 16:30 ./buildroot/output/images/sdcard.img
```

`-echr 0x1c` is optional and a personal preference.  It changes the QEMU escape character from the default of ctrl-a to ctrl-\ (FS or "file separator"), making it easier to use ctrl-a to go to the start of the command line ("emacs-style" bash line editing) at the expense of being able to send a SIGQUIT signal to a foreground process via the keyboard.

# Networking support under QEMU

Networking support under QEMU requires cdc_ether module to be loaded,
else eth0 will not appear in ipconfig -a. Loading the module before
bringing up the network will allow the DHCP config to work as expected.
Create a simple `/etc/init.d/S30qemu-net` with the contents below.
Add the file to `<repository-base>/base_external/rootfs_overlay/etc/init.d/`
to incorporate into the final image.

See <https://stackoverflow.com/questions/61562014/qemu-kernel-for-raspberry-pi-3-with-networking-and-virtio-support> and <https://gitlab.com/qemu-project/qemu/-/issues/198>
```
#!/bin/sh
#
# Start the QEMU network....
#

case "$1" in
  start)
	/sbin/modprobe cdc_ether
	;;
  stop)
	;;
  restart|reload)
	"$0" stop
	"$0" start
	;;
  *)
	echo "Usage: $0 {start|stop|restart}"
	exit 1
esac

exit $?
```