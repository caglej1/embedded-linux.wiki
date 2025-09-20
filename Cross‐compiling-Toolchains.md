# Native vs. Cross-compiling Toolchains
A **native toolchain** runs on the workstation and generates code for the workstation, usually x86.  
A **cross-compiling toolchain** runs on the workstation but generates code for the target.

Native toolchains are usually not used for embedded system development because:
* The target is too restricted in terms of storage and/or memory
* The target is very slow compared to your workstation
* You may not want to install all development tools on your target.

<img width="600" height=auto alt="Native and Cross-compiling toolchains" src="https://github.com/user-attachments/assets/e12ebd3c-1a5f-4588-8baa-77a80ba22e6e" />

# Architecture Tuple and Toolchain Prefix
_Architecture tuple_ names are used by many UNIX/Linux build mechanisms to identify machines.  
Ex: `arm-linux-gnueabihf, mips64el-linux-gnu, arm-vendor-none-eabihf`

The 3 or 4 parts of the tuples are:
1. The architecture name: _arm, riscv, mips64el,_ etc.
2. Optionally, a vendor name, which is a free-form string.
3. An operating system name, or none when not targeting an operating system.
4. The ABI/C library.

This tuple is used to:
* Configure/build software for a given platform.
* As a prefix of cross-compilation tools, to differentiate them from the native toolchain.
    * gcc → native compiler
    * arm-linux-gnueabihf-gcc → cross-compiler

# Components of GCC Toolchains
<img width="600" height=auto alt="Components of cross-compilation toolchain" src="https://github.com/user-attachments/assets/f9638cb7-fe14-479e-90c0-41157f44553e" />

## Binutils
A set of tools to generate and manipulate binaries (usually with the ELF format) for a given CPU architecture:
* `as` The assembler, that generates binary code from assembler source code.
* `ld` The linker.
* `ar, ranlib` To generate .a archives (static libraries).
* `objdump, readelf, size, nm, strings` To inspect binaries. Very useful analysis tools!
* `objcopy` To modify binaries.
* `strip` To strip parts of binaries that are just needed for debugging (reducing their size).

GNU Binutils: <https://www.gnu.org/software/binutils/>, GPL license

## C/C++ Compiler
GCC: GNU Compiler Collection, the famous free software compiler: <https://gcc.gnu.org/>

Can compile C, C++, Ada, Fortran, Java, Objective-C, Objective-C++, Go, etc. Can generate code for a large number of CPU architectures, including x86, ARM, RISC-V, and many others.

Available under the GPL license, libraries under the GPL with linking exception.

## Kernel Headers
The C standard library and compiled programs need to interact with the kernel. Information needed includes:
* Available system calls and their numbers
* Constant definitions.
* Data structures, etc.

<img width="396" height="277" alt="Kernel Headers" src="https://github.com/user-attachments/assets/2ec1bad6-2830-4153-af13-60c7470903ab" />

Compiling the C standard library requires kernel headers, and many applications also require them.

The headers are available in `<linux/...>` and `<asm/...>` and a few other directories corresponding to the ones visible in `include/uapi/` and in `arch/<arch>/include/uapi` in the kernel sources.

The kernel headers are extracted from the kernel sources using the `headers_install` kernel Makefile target.

System call numbers, in <asm/unistd.h>
```
#define __NR_exit 1
#define __NR_fork 2
#define __NR_read 3
```

Constant definitions, here in `<asm-generic/fcntl.h>`, included from
`<asm/fcntl.h>`, included from `<linux/fcntl.h>`  
```
#define O_RDWR 00000002
```

Data structures, here in `<asm/stat.h>` (used by the stat command)
```
struct stat {
unsigned long st_dev;
unsigned long st_ino;
[...]
};
```

The kernel to user space interface is **backward compatible**:
* Kernel developers are doing their best to never break existing programs when the kernel is upgraded.
* Hence, binaries generated with a toolchain using kernel headers older than the running kernel will work without problem, but won’t be able to use the new system calls, data structures, etc.
* Binaries generated with a toolchain using kernel headers newer than the running kernel might work only if they don’t use the recent features, otherwise they will break.

It’s usually fine to keep an old toolchain as long is it works fine for your project.

## C Standard Library
The C Standard Library is an essential component of a Linux system. It is the interface between the applications and the kernel.

Several C standard libraries are available: _glibc, uClibc, musl, klibc, newlib..._

The choice of the C standard library must be made at cross-compiling toolchain generation time, as the GCC compiler is compiled against a specific C standard library.

### Advice for choosing the C standard library
Start developing and debugging with _glibc_, which is the most standard solution.  
If you have size constraints, try to compile your app and then the entire filesystem with _uClibc_ or _musl_.

# Linux vs. Bare-metal Toolchain
Linux toolchain:
* Is a toolchain that includes a Linux-ready C standard library, which uses the Linux system calls to implement system services.
* Can be used to build Linux user-space applications, but also bare-metal code (firmware, bootloader, Linux kernel).
* Is identified by the linux OS identifier in the toolchain tuple: `arm-linux, arm-none-linux-gnueabihf`

Bare-metal toolchain:
* Is a toolchain that does not include a C standard library, or a very minimal one that isn’t tied to a particular operating system.
* Can be used to build only bare-metal code (firmware, bootloader, Linux kernel).
* Is identified by the none OS identifier in the toolchain tuple: `arm-none-eabi, arm-none-none-eabi` (vendor is none, OS is none).

# Alternative Compiler Suite (LLVM)
The LLVM project offers an alternative compiler suite to the GNU project (GCC compiler, binutils, GDB debugger).
* Clang, C/C++ compiler, <https://clang.llvm.org/>
* LLDB, debugger, <https://lldb.llvm.org/>
* LLD, linker, <https://lld.llvm.org/>
* And more, see <https://llvm.org/>

# Toolchain Options
These options need to be configured when building a toolchain.

## Application Binary Interface (ABI)
ABI defines the calling conventions (how functions arguments are passed, how the return value is passed, how system calls are made) and the orgainzation of structures (alignment, etc.). All binaries in a system are typically compiled with the same ABI, and the kernel must understand this ABI.  

On ARM 32-bit systems, there are two main ABIs:  **_EABI_ and _EABIhf_**
* _EABIhf_ passes floating-point arguments in floating-point registers → needs an ARM processor with a FPU (Floating Point Unit).

On RISC-V, there are several ABIs: **_ilp32, ilp32f, ilp32d, lp64, lp64f, and lp64d_**

## Floating Point Support
All ARMv7-A (32-bit) and ARMv8-A (64-bit) processors have a floating point unit.  

RISC-V cores with the F extension have a floating point unit.  

Some older ARM cores (ARMv4/ARMv5) or some RISC-V cores may not have a floating point unit.  

For processors without a floating point unit, there are two solutions for floating point computation. This decision taken at toolchain configuration time:
* Generate hard float code and rely on the kernel to emulate the floating point instructions. This is very slow.
* Generate soft float code, so that instead of generating floating point instructions, calls to a user space library are generated.  

For processors with a floating point unit, sometimes different FPU are possible.
For example on ARM: **_VFPv3, VFPv3-D16, VFPv4, VFPv4-D16, etc._**

## CPU Optimization Flags
GNU tools (gcc, binutils) can only be compiled for a specific target architecture at a time (ARM, x86, RISC-V...).  
gcc offers further options:
* `-march` allows to select a specific target instruction set.
* `-mtune` allows to optimize code for a specific CPU.
* For example: `-march=armv7` `-mtune=cortex-a8`
* `-mcpu=cortex-a8` can be used instead to allow gcc to infer the target instruction set (`-march=armv7`) and cpu optimizations (`-mtune=cortex-a8`).
* <https://gcc.gnu.org/onlinedocs/gcc/ARM-Options.html>  

At the GNU toolchain compilation time, values can be chosen. They are used:
* As the default values for the cross-compiling tools, when no other `-march`, `-mtune`, `-mcpu` options are passed.
* To compile the C library.

Note: LLVM (Clang, LLD...) utilities support multiple target architectures at once.

# Obtaining a Toolchain
Here are 3 methods of obtaining a toolchain.

## Build a Toolchain Manually
Building a cross-compiling toolchain manually is a fairly difficult process. There are lots of details to learn and many components to build with complicated configurations.  

Typical process is:
* Build dependencies of binutils/gcc (GMP, MPFR, ISL, etc.).
* Build binutils.
* Build a baremetal, first stage GCC.
* Extract kernel headers from the Linux source code.
* Build the C library using the first stage GCC.
* Build the second stage and final GCC supporting the Linux OS and the C library.  

There are many decisions to make about the components: C library, gcc and binutils versions, ABI, floating point mechanisms, etc. Not trivial to find correct combinations of these possibilities.

## Pre-compiled Toolchain
Solution that many people choose.
* Advantage: it is the simplest and most convenient solution.
* Drawback: you can’t fine tune the toolchain to your needs.

Make sure the toolchain you find meets your requirements: CPU, endianness, C library, component versions, version of the kernel headers, ABI, soft float or hard float, etc.

Some possibilities:
* Toolchains packaged by your distribution, for example Ubuntu package [gcc-arm-linux-gnueabihf](https://packages.ubuntu.com/search?keywords=gcc-arm-linux-gnueabihf) or Fedora [gcc-arm-linux-gnu](https://packages.fedoraproject.org/pkgs/cross-gcc/gcc-arm-linux-gnu/). Often limited to ARM/ARM64 with glibc.
* Bootlin’s GNU toolchains, most CPU architectures, with glibc/uClibc/musl, <https://toolchains.bootlin.com>
* ARM and ARM64 toolchains released by ARM, <https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads>

## Toolchain Building Utilities
Use utilities that **automate the process of building the toolchain.**  

Advantages:
* You don’t need to mess with all the details of the build process (same as with the pre-compiled toolchain).  
* Offers more flexibility in terms of toolchain configuration, component version selection, etc.
* Allows to rebuild the toolchain if needed to fix a bug or security issue.
* They also usually contain several patches that fix known issues with the different components on some architectures.
* Multiple tools with identical principle: shell scripts or Makefile that automatically fetch, extract, configure, compile and install the different components.

### Crosstool-ng
Rewrite of the older Crosstool, with a menuconfig-like configuration system.  

Feature-full: supports uClibc, glibc and musl, hard and soft float, many architectures.

Actively maintained.

<https://crosstool-ng.github.io/>

### Root Filesystem Build System
Many root filesystem build systems also allow the construction of a cross-compiling toolchain:

**Buildroot**
* Makefile-based. Can build glibc, uClibc and musl based toolchains, for a wide range of architectures. Use `make sdk` to only generate a toolchain.
* <https://buildroot.org>

**PTXdist**
* Makefile-based, maintained mainly by Pengutronix, supporting only glibc and uClibc (version 2023.01 status).
* <https://www.ptxdist.org/>

**OpenEmbedded / Yocto Project**
* A featureful, but more complicated build system, supporting only glibc and musl.
* <https://www.openembedded.org/>
* <https://www.yoctoproject.org/>