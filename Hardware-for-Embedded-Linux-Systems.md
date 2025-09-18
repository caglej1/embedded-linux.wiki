# Processor and Architecture
The Linux kernel supports a variety of 32 and 64 bit architectures, including:
* x86 and x86-64
* ARM (including hundreds of System on Chips (SoCs))
* RISC-V
* PowerPC
* MIPS
* Microblaze
* And more!

MMU (Memory Management Unit) and no-MMU architectures are supported.  

8 and 16 bit microcontrollers are **NOT** supported.  

The toolchain, bootloader and kernel are architecture-**dependent**. All other components are typically architecture-**independent**.  

# RAM
A realistic Linux system usually requires at least 32 MB of RAM, but a basic Linux system can work within 8 MB of RAM.  

# Storage
At least 4 MB of storage is needed for a basic Linux system.  

**Block Storage**: SD/MMC/eMMC, USB mass storage, SATA, etc.  

**Raw flash storage**: NAND and NOR, with specific filesystems.  

# Communication
Many common communication buses are supported by the Linux kernel:
* I2C
* SPI
* 1-wire
* SDIO
* PCI
* USB
* CAN

Also networking support:
* Ethernet, Wifi, Bluetooth, CAN, etc.
* IPv4, IPv6, TCP, UDP, SCTP, DCCP, etc.
* Firewalling, routing, multicast.