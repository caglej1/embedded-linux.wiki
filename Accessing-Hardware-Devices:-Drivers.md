# Kernel Drivers
## Typical Software Stack for Hardware Access
From the bottom to the top:
* A **_bus controller driver_** in the kernel drives an I2C, SPI, USB, PCI controller.
* A **_bus subsystem_** provides an API for drivers to access a particular type of bus: I2C, SPI, PCI, USB, etc.
* A **_device driver_** in the kernel drives a particular device connected to a given bus.
* A **_driver subsystem_** exposes features of certain class of devices, through a **_standard kernel/user-space interface_**.
* An application can access the device through this standard **_kernel/user-space interface_** either directly or through a library.

The rightmost image below illustrates the typical software stack with a GPIO expander.

<img width="300" height=auto alt="Software stack for hardware access" src="https://github.com/user-attachments/assets/348623d5-9b3d-47b2-9f86-f793a7787ac9" />
<img width="463" height=auto alt="Hardware access stack GPIO expander" src="https://github.com/user-attachments/assets/32757b5a-14e1-4c93-86d1-ec37f67f8f7c" />

## Standardized User-space Interface
Strong advantage of kernel drivers: they expose a standard _kernel to user-space interface_.

All devices of the same class (e.g GPIO controllers) will expose the same _kernel to user-space interface_.

Applications don’t have to know the details of the GPIO controller, they just need to know the standard user-space interface valid for all GPIO controllers.

Applications can use existing open-source libraries that leverage this standard user-space interface.

Such kernel drivers can also be used internally inside the kernel, for example if one driver needs to control a GPIO directly (reset signal, interrupt signal, etc.).

## Example Kernel Subsystems for Device Classes
* Networking stack for Ethernet, WiFi, CAN, 802.15.4, etc.
* GPIO
* Video4Linux for camera, video encoders/decoders
* DRM for display controllers, GPU
* ALSA for audio
* IIO for ADC, DAC, gyroscopes, sensors, and more
* MTD for flash memory
* PWM
* Input for keyboard, mouse, touchscreen, joystick
* Watchdog
* RTC for real-time clocks
* remoteproc for auxiliary processors
* crypto for cryptographic accelerators
* hwmon for hardware monitoring sensors
* block layer for block storage
* and many more...

## Accessing Devices Directly From User-space
Even though device drivers in the kernel are preferred, it is also possible to access devices directly from user-space.

Especially useful for very specific devices that do not fit in any existing kernel subsystems.

The kernel provides the following mechanisms, depending on the bus:
* I2C: [i2c-dev](https://docs.kernel.org/i2c/dev-interface.html)
* SPI: [spidev](https://docs.kernel.org/spi/spidev.html)
* Memory-mapped: [UIO](https://docs.kernel.org/driver-api/uio-howto.html)
* USB: `/dev/bus/usb`, through [libusb](https://libusb.info/)
* PCI: [sysfs entries for PCI](https://docs.kernel.org/PCI/sysfs-pci.html)

The image below illustrates accessing a GPIO controller directly from user-space. This is not recommended. For a GPIO controller, a kernel driver is preferred.  

<img width="465" height=auto alt="Hardware access directly from user-space" src="https://github.com/user-attachments/assets/a2b835d5-caeb-4c4b-9909-7fba03a188ab" />

## Potential Problems with User-space Drivers
You write your GPIO driver in user-space: other kernel drivers cannot use GPIOs from this GPIO controller.
* Other devices that use GPIO signals from this controller for reset, interrupt, etc. cannot control/configure those signals.
* Your application is less portable: it will take many changes to support another type of GPIO controller.

You write your touchscreen driver in user-space: the standard Linux graphics stack components cannot use your touchscreen.

You write your network driver in user-space:
* You can probably send/receive packets.
* But you cannot leverage the Linux kernel networking stack for IP, TCP, UDP, etc.
* And none of the Linux networking applications can use your network device.

## Upstream Drivers vs. Out-of-tree Drivers
The **upstream **Linux kernel contains thousands of drivers:
* This is the best place to look for drivers.
* Drivers have been reviewed and approved by the community.
* They comply with standard interfaces.

Vendor kernels often include additional drivers, directly in the kernel tree.

Device vendors sometimes also provide **out of tree** drivers:
* Their source code is provided separately from the Linux kernel tree.
* Quality is often dubious.
* Compatibility issues when updating to newer kernel releases.
* Not always use standard user-space interfaces.
* Avoid them when possible!

## Finding Linux Kernel Drivers
`grep` in the Linux kernel tree is your best friend:
* For I2C, SPI and memory-mapped devices, matching of the driver is done based on the device name → `grep` for variants of the device name and vendor.
* For USB, PCI, matching is done either on the vendor ID/product ID, or the class → `grep` for these.

Driver file names are sometimes named in a “generic” way, not necessarily reflecting all devices they support.
* Example: `drivers/gpio/gpio-pca953x.c` supports much more than just PCA953x.

# User-space Interfaces to Drivers
For a high-level perspective: three main interfaces to access hardware devices exposed by the Linux kernel:
* Device nodes in `/dev`
* Entries in the _sysfs _filesystem.
* Network sockets and related APIs.

## Devices in _/dev/_
One of the kernel important roles is to allow applications to access hardware devices.

In the Linux kernel, most devices are presented to user space applications through two different abstractions:
* **Character** device
* **Block** device

Internally, the kernel identifies each device by a triplet of information:
* **Type** (character or block)
* **Major** (typically the category of device)
* **Minor** (typically the identifier of the device)

### Block vs. Character Devices
Block devices:
* A device composed of fixed-sized blocks, that can be read and written to store data.
* Used for hard disks, USB keys, SD cards, etc.

Character devices:
* Originally, an infinite stream of bytes, with no beginning, no end, no size. The pure example: a serial port.
* Used for serial ports, terminals, but also sound cards, video acquisition devices, frame buffers.
* Most of the devices that are not block devices are represented as character devices by the Linux kernel.

## Devices: Everything is a File
A very important UNIX design decision was to represent most _system objects_ as files.  
It allows applications to manipulate all _system objects_ with the normal file API (`open`, `read`, `write`, `close`, etc.).

So, devices had to be represented as files to the applications. This is done through a special artifact called a **device file**.  
It is a special type of file, that associates a file name visible to user space applications to the triplet (_type, major, minor_) that the kernel understands.

All _device files_ are by convention stored in the `/dev` directory.

Example of device files in a Linux system:
```
$ ls -l /dev/ttyS0 /dev/tty1 /dev/sda /dev/sda1 /dev/sda2 /dev/sdc1 /dev/zero
brw-rw---- 1 root disk 8, 0 2011-05-27 08:56 /dev/sda
brw-rw---- 1 root disk 8, 1 2011-05-27 08:56 /dev/sda1
brw-rw---- 1 root disk 8, 2 2011-05-27 08:56 /dev/sda2
brw-rw---- 1 root disk 8, 32 2011-05-27 08:56 /dev/sdc
crw------- 1 root root 4, 1 2011-05-27 08:57 /dev/tty1
crw-rw---- 1 root dialout 4, 64 2011-05-27 08:56 /dev/ttyS0
crw-rw-rw- 1 root root 1, 5 2011-05-27 08:56 /dev/zero
```

Example C code that uses the usual file API to write data to a serial port:
```
int fd;
fd = open("/dev/ttyS0", O_RDWR);
write(fd, "Hello", 5);
close(fd);
```

## Creating Device Files
Before Linux 2.6.32, on basic Linux systems, the device files had to be created manually using the `mknod` command:
* `mknod /dev/<device> [c|b] major minor`
* Needs root privileges.
* Coherency between device files and devices handled by the kernel was left to the system developer.

The `devtmpfs` virtual filesystem can be mounted on /dev → the kernel automatically creates/removes device files.
* CONFIG_DEVTMPFS_MOUNT → asks the kernel to mount _devtmpfs_ automatically at boot time (except when booting on an initramfs).

### Better Handling of Device Files: _udev_ and _mdev_
devtmpfs is great, but its capabilities are limited, so complementary solutions exist.

**udev**
* daemon that receives events from the kernel about devices appearing/disappearing.
* can create/remove device files (but that’s done by _devtmpfs_ now), adjust permission/ownership, load kernel modules automatically, create symbolic links to devices.
* according to rules files in `/lib/udev/rules.d` and `/etc/udev/rules.d`
* used in almost all desktop Linux distributions
* <https://en.wikipedia.org/wiki/Udev>

**mdev**
* lightweight implementation of _udev_, part of Busybox
* <https://wiki.gentoo.org/wiki/Mdev>

## Examples of User-space Interfaces in /dev
* Serial-ports: `/dev/ttyS*`, `/dev/ttyUSB*`, `/dev/ttyACM*`, etc.
* GPIO controllers (modern interface): `/dev/gpiochipX`
* Block storage devices: `/dev/sd*`, `/dev/mmcblk*`, `/dev/nvme*`
* Flash storage devices: `/dev/mtd*`
* Display controllers and GPUs: `/dev/dri/*`
* Audio devices: `/dev/snd/*`
* Camera devices: `/dev/video*`
* Watchdog devices: `/dev/watchdog*`
* Input devices: `/dev/input/*`
* and many more...

## _sysfs _Filesystem
* `block/`, symlinks to all block devices, in `/sys/devices`
* `bus/`, one sub-folder by type of bus.
* `class/`, one sub-folder per class (category of devices): input, leds, pwm, etc.
* `dev/`
    * `block/`, one symlink per block device, named after major/minor.
    * `char/`, one symlink per character device, named after major/minor.
* `devices/`, all devices in the system, organized in a slightly chaotic way.
* `firmware/`, representation of firmware data.
    * `devicetree/`, directory and file representation of Device Tree nodes and properties.
* `fs/`, properties related to filesystem drivers.
* `kernel/`, properties related to various kernel subsystems.
* `module/`, properties about kernel modules.
* `power/`, power-management related properties.

All devices are visible in _sysfs_, whether they have an interface in `/dev` or not.
* Usually `/dev` is to access the device.
* `/sys` is more about properties of the devices.
    * However, some devices only have a _sysfs_ interface.
* LED: `/sys/class/leds`
* PWM: `/sys/class/pwm`
* IIO: `/sys/bus/iio`
* etc.

## Accessing GPIOs
A class of devices worth mentioning is GPIOs (_General Purpose Input Output_)
The GPIOs can be accessed through a legacy interface in /sys/class/gpios
* You will find many instructions on the Internet about how to drive GPIOs through this interface.

However, this interface is deprecated and has multiple shortcomings:
* GPIOs remain exported if the process using them crashes.
* Need to compute the GPIO numbers, such numbers are not stable.

A new interface recommended: [**libgpiod**](https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/)
* Based on `/dev/gpiochipx` character devices.
* Implementing advanced features not possible with the legacy interface.
* Of course, this is a C library.
* But it also provides command line utilities: `gpiodetect`, `gpioset`, `gpioget` ...
* The only constraint is to cross-compile them for your target (the legacy interface could be used without any additional software).

## Other Virtual Filesystems
**_debugfs_**
* Conventionally mounted in `/sys/kernel/debug`
* Contains lots of debug information from the kernel, including device related.
* `/sys/kernel/debug/pinctrl` for pin-mux debugging, `/sys/kernel/debug/gpio` for GPIO debugging, `/sys/kernel/debug/pwm` for PWM debugging, etc.
* <https://www.kernel.org/doc/html/latest/filesystems/debugfs.html>

**_configfs_**
* Conventionally mounted in `/sys/kernel/config`
* Allows to manage configuration of advanced kernel mechanisms.
* Example: configuration of USB gadget functionalities.
* [Documentation/filesystems/configfs.rst](https://elixir.bootlin.com/linux/v6.16.8/source/Documentation/filesystems/configfs.rst)