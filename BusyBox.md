# Why BusyBox?
A Linux system needs a basic set of programs to work:
* An init program.
* A shell.
* Various basic utilities for file manipulation and system configuration.

In normal GNU/Linux systems, these programs are provided by different projects:
* `coreutils`, `bash`, `grep`, `sed`, `tar`, `wget`, `modutils`, etc. are all different projects.
* A lot of different components to integrate.
* Components not designed with embedded systems constraints in mind: they are not very configurable and have a wide range of features.

BusyBox is an alternative solution, extremely common on embedded systems.

# General Purpose Toolbox
<https://www.busybox.net/>

Rewrite of many useful UNIX command line utilities.
* Integrated into a single project, which makes it easy to work with.
* Great for embedded systems: highly configurable, no unnecessary features.
* Called the Swiss Army Knife of Embedded Linux

License: GNU GPLv2

Alternative: Toybox, BSD licensed

# Root Filesystem
All the utilities are compiled into a single executable, `/bin/busybox`
* Symbolic links to `/bin/busybox` are created for each application integrated into BusyBox.

For a fairly featureful configuration, less than 500KB (statically compiled with uClibc) or less than 1MB (statically compiled with glibc).

<img width="350" height=auto alt="BusyBox root filesystem" src="https://github.com/user-attachments/assets/ec8835e2-b32b-4871-aa91-b61a183ad2d1" />

# Configuring BusyBox
Get the latest stable sources from <https://busybox.net>

Configure BusyBox (creates a .config file):
* `make defconfig`  
Good to begin with BusyBox.  
Configures BusyBox with all options for regular users.
* `make allnoconfig`  
Unselects all options. Good to configure only what you need.

`make menuconfig` (text)
Same configuration interfaces as the ones used by the Linux kernel (though older
versions are used, causing `make xconfig` to be broken in recent distros).

# Compiling BusyBox
Set the cross-compiler prefix in the configuration interface: Settings -> Build Options -> Cross Compiler prefix  
Example: `arm-linux-`

Set the installation directory in the configuration interface: Settings -> Installation Options -> Destination path for 'make install'

Add the cross-compiler path to the PATH environment variable:  
```
export PATH=$HOME/x-tools/arm-unknown-linux-uclibcgnueabi/bin:$PATH
```

Compile BusyBox:
```
make
```

Install it (this creates a UNIX directory structure with symbolic links to the busybox executable):
```
make install
```

# BusyBox init
BusyBox provides an implementation of an `init` program.

Simpler than the init implementation found on desktop/server systems (_SysV init_ or _systemd_)

A single configuration file: `/etc/inittab`
* Each line has the form `<id>::<action>:<process>`

Allows to start system services at startup, to control system shutdown, and to make sure that certain services are always running on the system.

See [examples/inittab](https://elixir.bootlin.com/busybox/1.37.0/source/examples/inittab) in BusyBox for details on the configuration.