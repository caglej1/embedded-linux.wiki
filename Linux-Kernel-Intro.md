<img width="500" height=auto alt="Linux kernel in the system" src="https://github.com/user-attachments/assets/77192d94-607e-41e1-ad2d-6bbdd98d5dce" />

# Linux Kernel Main Roles
**Manage all the hardware resources**: CPU, memory, I/O.

Provide a **set of portable, architecture and hardware independent APIs** to allow user space applications and libraries to use the hardware resources.

**Handle concurrent accesses and usage** of hardware resources from different applications.
* Example: a single network interface is used by multiple user space applications through various network connections. The kernel is responsible for “multiplexing” the hardware resource.

# System Calls
The main interface between the kernel and user space is the set of **system calls**.

There are about 400 system calls that provide the main kernel services.
* File and device operations, networking operations, inter-process communication, process management, memory mapping, timers, threads, synchronization
primitives, etc.

This interface is stable over time: only new system calls can be added by the kernel developers.

This system call interface is wrapped by the C library, and user space applications usually never make a system call directly but rather use the corresponding C library function.

# Pseudo Filesystems
Linux makes system and kernel information available in user space through pseudo filesystems, sometimes also called **virtual filesystems**.

Pseudo filesystems allow applications to see directories and files that do not exist on any real storage: they are created and updated on the fly by the kernel.

The two most important pseudo filesystems are:
* `proc`, usually mounted on `/proc`:
    * Operating system related information (processes, memory management parameters...)
* `sysfs`, usually mounted on `/sys`:
    * Representation of the system as a tree of devices connected by buses. Information gathered by the kernel frameworks managing these devices.

# Linux Kernel Sources
Kernel sources can be categorized as official or non-official.

## Official Sources
The mainline versions of the Linux kernel, as released by Torvalds.
* These versions follow the development model of the kernel (master branch).
* They may not contain the latest developments from a specific area yet.
* A good pick for products development phase.
* <https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git>

The stable versions of the Linux kernel, as maintained by a maintainers group.
* These versions do not bring new features compared to Linus’ tree.
* Only bug fixes and security fixes are pulled there.
* Each version is stabilized during the development period of the next mainline kernel.
* Certain versions can be maintained for much longer, 2+ years.
* A good pick for products commercialization phase.
* <https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git>

## Non-official Sources
Many chip vendors supply their own kernel sources.
* Focusing on hardware support first.
* Can have a very important delta with mainline Linux.
* Sometimes they break support for other platforms/devices without caring.
* Useful in early phases only when mainline hasn’t caught up yet (many vendors invest in the mainline kernel at the same time).
* Suitable for PoC, not suitable for products on the long term as usually no updates are provided to these kernels.
• Getting stuck with a deprecated system with broken software that cannot be updated has a real cost in the end.

Many kernel sub-communities maintain their own kernel, with usually newer but fewer stable features, only for cutting-edge development.
* Architecture communities (ARM, MIPS, PowerPC, etc).
* Device drivers communities (I2C, SPI, USB, PCI, network, etc).
* Other communities (real-time, etc).
* Not suitable to be used in products.

# Kernel Configuration
The kernel contains thousands of device drivers, filesystem drivers, network protocols and other configurable items.

Thousands of options are available, that are used to selectively compile parts of the kernel source code.

The kernel configuration is the process of defining the set of options with which you want your kernel to be compiled.

The set of options depends
* On the target architecture and on your hardware (for device drivers, etc.).
* On the capabilities you would like to give to your kernel (network capabilities, filesystems, real-time, etc.). Such generic options are available in all architectures.

## Build System
The kernel configuration and build system is based on multiple Makefiles. Use the `make` tool, which parses the Makefile.  
**Targets** define which action should be done (configuration, compilation, installation, etc.). Run `make help` to see all available targets.

One only interacts with the main Makefile, present at the **top directory** of the kernel source tree. Example: `make <target>`

## Specifying Target Architecture
Specify the architecture for the kernel to build:
* Set ARCH to the name of a directory under **arch/**:
    * `ARCH=arm` or `ARCH=arm64` or `ARCH=riscv`, etc.

By default, the kernel build system assumes that the kernel is configured and built for the host architecture (x86 in our case, native kernel compiling).

The kernel build system will use this setting to:
* Use the configuration options for the target architecture.
* Compile the kernel with source code and headers for the target architecture.

## Choose a Compiler
The compiler invoked by the kernel Makefile is `$(CROSS_COMPILE)gcc`

Specifying the compiler is already needed at configuration time, as some kernel configuration options depend on the capabilities of the compiler.
When compiling natively:
* Leave CROSS_COMPILE undefined and the kernel will be natively compiled for the host architecture using gcc.

When using a cross-compiler:
* Specify the prefix of your cross-compiler executable, for example for _arm-linux-gnueabi-gcc_: `CROSS_COMPILE=arm-linux-gnueabi-`

Set LLVM to 1 to compile your kernel with Clang.

## Specifying ARCH and CROSS_COMPILE
There are actually two ways of defining ARCH and CROSS_COMPILE:
* Pass ARCH and CROSS_COMPILE on the make command line:
    * `make ARCH=arm CROSS_COMPILE=arm-linux- ...`
    * Drawback: it is easy to forget to pass these variables when you run any make command, causing your build and configuration to be screwed up.
* Define ARCH and CROSS_COMPILE as environment variables:
    * `export ARCH=arm`
    * `export CROSS_COMPILE=arm-linux-`
    * Drawback: it only works inside the current shell or terminal. You could put these settings in a file that you source every time you start working on the project.

## Initial Configuration
Start with a kernel configuration that works for you hardware and root filesystem.
* Desktop or server case:
    * Advisable to start with the configuration of your running kernel: ``cp /boot/config-`uname -r` .config``
* Embedded platform case:
    * Default configurations stored in-tree as minimal configuration files (only listing settings that are different with the defaults) in arch/`<arch>`/configs/
    * make help will list the available configurations for your platform.
    * To load a default configuration file, just run make foo_defconfig (will erase your current .config!).
        * On ARM 32-bit, there is usually one default configuration per CPU family.
        * On ARM 64-bit, there is only one big default configuration to customize.

## Create Your Own Default Configuration
Use a tool such as `make menuconfig` to make changes to the configuration.

Saving your changes will overwrite your .config (not tracked by Git).

When happy with it, create your own default configuration file:
* Create a minimal configuration (non-default settings) file: `make savedefconfig`
* Save this default configuration in the right directory: `mv defconfig arch/<arch>/configs/myown_defconfig`
* Add this file to Git.

This way, you can share a reference configuration inside the kernel sources and other developers can now get the same .config as you by running
`make myown_defconfig`

When you use an embedded build system (Buildroot, OpenEmbedded) use its specific commands. E.g. `make linux-menuconfig` and `make linux-update-defconfig` in Buildroot.

## Built-in or Module?
The **kernel image** is a **single file**, resulting from the linking of all object files that correspond to features enabled in the configuration
* This is the file that gets loaded in memory by the bootloader.
* All built-in features are therefore available as soon as the kernel starts, at a time where no filesystem exists.

Some features (device drivers, filesystems, etc.) can however be compiled as **modules**.
* These are plugins that can be loaded/unloaded dynamically to add/remove features to the kernel.
* Each module is stored as a separate file in the filesystem, and therefore access to a filesystem is mandatory to use modules.
* This is not possible in the early boot procedure of the kernel, because no filesystem is available.

## Kernel Option Types
There are different types of options, defined in Kconfig files:
* `bool` options, they are either:
    * `_true_` (to include the feature in the kernel) or
    * `_false_` (to exclude the feature from the kernel)
* `tristate` options, they are either:
    * `_true_` (to include the feature in the kernel image) or
    * `_module_` (to include the feature as a kernel module) or
    * `_false_` (to exclude the feature)
* int options, to specify integer values.
* hex options, to specify hexadecimal values.
    * Example: `CONFIG_PAGE_OFFSET=0xC0000000`
* string options, to specify string values.
    * Example: `CONFIG_LOCALVERSION=-no-network`
    * Useful to distinguish between two kernels built from different options.

## Kernel Options Dependencies
Enabling a network driver requires the network stack to be enabled, therefore configuration symbols have two ways to express dependencies:
* `depends on` dependency:  
config B
    * depends on A  

B is not visible until A is enabled. Works well for dependency chains.

`select` dependency:  
config A
    * select B

When A is enabled, B is enabled too (and cannot be disabled manually).  
Should preferably not select symbols with depends on dependencies.  
Used to declare hardware features or select libraries.

Example:  
```
config SPI_ATH79
    tristate "Atheros AR71XX/AR724X/AR913X SPI controller driver"
    depends on ATH79 || COMPILE_TEST
    select SPI_BITBANG
    help
      This enables support for the SPI controller present on the Atheros AR71XX/AR724X/AR913X SoCs.
```

## Kernel Configuration Details
The configuration is stored in the **.config file** at the root of kernel sources.
* Simple text file, `CONFIG_PARAM=value`
* Options are grouped by sections and are prefixed with `CONFIG_`
* ”No” value is encoded as `# CONFIG_FOO is not set`
* Included by the top-level kernel Makefile.
* Typically not edited by hand because of the dependencies.

```
#
# CD-ROM/DVD Filesystems
#
CONFIG_ISO9660_FS=m
CONFIG_JOLIET=y
CONFIG_ZISOFS=y
CONFIG_UDF_FS=y
# end of CD-ROM/DVD Filesystems
#
# DOS/FAT/EXFAT/NT Filesystems
#
CONFIG_FAT_FS=y
CONFIG_MSDOS_FS=y
# CONFIG_VFAT_FS is not set
CONFIG_FAT_DEFAULT_CODEPAGE=437
# CONFIG_EXFAT_FS is not set
```

## make oldconfig
`make oldconfig`

Useful to upgrade a .config file from an earlier kernel release.

Asks for values for new parameters.  
... unlike `make menuconfig` and `make xconfig` which silently set default values for new parameters.

If you edit a .config file by hand, it’s useful to run make oldconfig afterwards, to set values to new parameters that could have appeared because of dependency changes.

## Undoing Configuration Changes
A frequent problem:  
After changing several kernel configuration settings, your kernel no longer works.

If you don’t remember all the changes you made, you can get back to your previous configuration:  
`$ cp .config.old .config`

All the configuration tools keep this .config.old backup copy.

# Compiling and Installing the Kernel
## Kernel Compilation
`make`

Only works from the top kernel source directory.

Should not be performed as a privileged user.

Run several **j**obs in parallel. $(nproc) to fully load the CPU and I/Os at all times.  
Example: `make -j20`

To recompile faster (7x according to some benchmarks), use the ccache compiler cache:  
`export CROSS_COMPILE="ccache arm-linux-"`

## Kernel Compilation Results
`_arch/<arch>/boot/Image_`, uncompressed kernel image that can be booted.

`_arch/<arch>/boot/*Image*_`, compressed kernel images that can also be booted.  
* `bzImage` for x86, `zImage` for ARM, `Image.gz` for RISC-V, `vmlinux.bin.gz` for ARC, etc.

`arch/<arch>/boot/dts/<vendor>/*.dtb`, compiled Device Tree Blobs.

All kernel modules, spread over the kernel source tree, as .ko (Kernel Object) files.

`vmlinux`, a raw uncompressed kernel image in the ELF format, useful for debugging purposes but generally not used for booting purposes.

## Kernel Installation: Native Case
`sudo make install`
* Does the installation for the host system by default

Installs
* `/boot/vmlinuz-<version>`  
Compressed kernel image. Same as the one in `arch/<arch>/boot`
* `/boot/System.map-<version>`  
Stores kernel symbol addresses for debugging purposes (obsolete: such information is usually stored in the kernel itself).
* `/boot/config-<version>`  
Kernel configuration for this version.

In GNU/Linux distributions, typically re-runs the bootloader configuration utility to make the new kernel available at the next boot.

## Kernel Installation: Embedded Case
`make install` is rarely used in embedded development, as the kernel image is a single file, easy to handle.

Another reason is that there is no standard way to deploy and use the kernel image.

Therefore making the kernel image available to the target is usually manual or done through scripts in build systems.

It is however possible to customize the make install behavior in `arch/<arch>/boot/install.sh`

## Module Installation: Native Case
`sudo make modules_install`
* Does the installation for the host system by default, so needs to be run as root.

Installs all modules in `/lib/modules/<version>/`
* `kernel/`  
Module .ko (Kernel Object) files, in the same directory structure as in the sources.
* `modules.alias`, `modules.alias.bin`  
Aliases for module loading utilities
* `modules.dep`, `modules.dep.bin`  
Module dependencies. Kernel modules can depend on other modules, based on the symbols (functions and data structures) they use.
* `modules.symbols`, `modules.symbols.bin`  
Tells which module a given symbol belongs to (related to module dependencies).
* `modules.builtin`  
List of built-in modules of the kernel.

## Module Installation: Embedded Case
In embedded development, you can’t directly use `make modules_install` as it would install target modules in `/lib/modules` on the host!

The `INSTALL_MOD_PATH` variable is needed to generate the module related files and install the modules in the target root filesystem instead of your host root filesystem (no need to be root):  
`make INSTALL_MOD_PATH=<dir>/ modules_install`

## Kernel Building Overview
<img width="600" height=auto alt="Kernel building overview" src="https://github.com/user-attachments/assets/ab0da931-c2aa-42f1-a36e-dcb7be3d47e9" />

# Booting the Kernel
## Hardware Description
Many embedded architectures have a lot of non-discoverable hardware (serial, Ethernet, I2C, Nand flash, USB controllers...).

This hardware needs to be described and passed to the Linux kernel.

The bootloader/firmware is expected to provide this description when starting the kernel:
* On x86: using ACPI tables
* On most embedded devices: using an OpenFirmware Device Tree (DT)

This way, a kernel supporting different SoCs knows which SoC and device initialization hooks to run on the current board.

## Customize Your Board Device Tree
Kernel developers write **Device Tree Sources** (DTS), which become **Device Tree Blobs** (DTB) once compiled.

There is one different Device Tree for each board/platform supported by the kernel, available in `arch/<arch>/boot/dts/<vendor>/<board>.dtb` (`arch/arm/boot/dts/<board>.dtb` on ARM 32 before Linux 6.5).

As a board user, you may have legitimate needs to customize your board device tree:
* To describe external devices attached to non-discoverable busses and configure them.
* To configure pin muxing: choosing what SoC signals are made available on the board external connectors. See <http://linux.tanzilli.com/> for a web service doing this interactively.
* To configure some system parameters: flash partitions, kernel command line (other ways exist)

## Booting with U-Boot
On ARM32, U-Boot can boot zImage (`bootz` command).

On ARM64 or RISC-V, it boots the Image file (`booti` command).

In addition to the kernel image, U-Boot should also pass a DTB to the kernel.

The typical boot process is therefore:
1. Load `zImage` at address **X** in memory.
2. Load `<board>.dtb` at address **Y** in memory.
3. Start the kernel with `boot[z|i] X - Y`  
The - in the middle indicates no _initramfs_

## Kernel Command Line
In addition to the compile time configuration, the kernel behavior can be adjusted with no recompilation using the **kernel command line**.

The kernel command line is a string that defines various arguments to the kernel:
* It is very important for system configuration.
* `root=` for the root filesystem (covered later)
* `console=` for the destination of kernel messages
* Example: `console=ttyS0 root=/dev/mmcblk0p2 rootwait`
* Many more exist. The most important ones are documented in admin-guide/kernel-parameters in kernel documentation.

## Passing the Kernel Command Line
U-Boot carries the Linux kernel command line string in its `bootargs` environment variable.

Right before starting the kernel, it will store the contents of `bootargs` in the `chosen` section of the Device Tree.

The kernel will behave differently depending on its configuration:
* If `CONFIG_CMDLINE_FROM_BOOTLOADER` is set:  
The kernel will use only the string from the bootloader.
* If `CONFIG_CMDLINE_FORCE` is set:  
The kernel will only use the string received at configuration time in `CONFIG_CMDLINE`.
* If `CONFIG_CMDLINE_EXTEND` is set:  
The kernel will concatenate both strings.

## Kernel Log
The kernel keeps its messages in a circular buffer in memory. The size is configurable using `CONFIG_LOG_BUF_SHIFT`.

When a module is loaded, related information is available in the kernel log.

Kernel log messages are available through the `dmesg` command (**d**iagnostic **mes**sa**g**e)

Kernel log messages are also displayed on the console pointed by the `console=kernel` command line argument.
* Console messages can be filtered by level using the `loglevel` parameter:
    * `loglevel=` allows to filter messages displayed on the console based on priority.
    * `ignore_loglevel` (same as `loglevel=8`) will lead to all messages being printed.
    * `quiet` (same as `loglevel=0`) prevents any message from being displayed on the console.
* Example: `console=ttyS0 root=/dev/mmcblk0p2 loglevel=5`

It is possible to write to the kernel log from user space:  
`echo "<n>Debug info" > /dev/kmsg`












