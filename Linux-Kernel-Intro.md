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

# Initial Configuration
Start with a kernel configuration that works for you hardware and root filesystem.
* Desktop or server case:
    * Advisable to start with the configuration of your running kernel: ``cp /boot/config-`uname -r` .config``
* Embedded platform case:
    * Default configurations stored in-tree as minimal configuration files (only listing settings that are different with the defaults) in arch/`<arch>`/configs/
    * make help will list the available configurations for your platform.
    * To load a default configuration file, just run make foo_defconfig (will erase your current .config!).
        * On ARM 32-bit, there is usually one default configuration per CPU family.
        * On ARM 64-bit, there is only one big default configuration to customize.













