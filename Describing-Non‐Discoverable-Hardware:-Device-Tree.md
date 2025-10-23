# Discoverable vs. Non-Discoverable Hardware
Some hardware busses provide **discoverability** mechanisms
* E.g: PCI(e), USB
* One does not need to know ahead of time what will be connected on these busses.
* Devices can be enumerated and identified at runtime.
* Concept of vendor ID, product ID, device class, etc.

But many hardware busses do not provide discoverability mechanisms
* E.g: I2C, SPI, 1-wire, memory-mapped, etc.
* One needs to know what is connected on those busses, and how they are connected to the rest of the system.
* Embedded systems typically make extensive use of such busses.

# Hardware Description for Non-Discoverable Hardware
Allows the operating system or bootloader to know things like:
* This **system-on-chip** has:
* 2 Cortex-A7 CPU cores
* 2 memory-mapped UART controllers of _this_ variant, one with registers at `0x5c000000` and IRQ _37_, and another with registers at `0x4000e000` and IRQ _38_
* 3 I2C controllers of _that_ variant, with registers at _those_ memory-mapped addresses, _those_ IRQs and taking their input clock from _this_ source
* This **board** has a CS42L51 audio codec
* Connected on the I2C bus 1 of the SoC, at slave address 0x4A
* Connected to the SAI interface 2 of the SoC
* With its reset signal connected to GPIO 67 of the SoC
* ...

These details **cannot** be guessed by the operating system/bootloader.

# Ways to Describe Non-Discoverable Hardware
1. Directly in the **OS/bootloader code**
* Using compiled data structures, typically in C.
* How it was done on most embedded platforms in Linux, U-Boot.
* Considered not maintainable/sustainable on ARM32, which motivated the move to another solution.
2. Using *ACPI* tables
* On x86 systems, but also on a subset of ARM64 platforms.
* Tables provided by the firmware.
3. Using a **Device Tree**
* Originates from **OpenFirmware**, defined by Sun, used on SPARC and PowerPC.
    * That’s why many Linux/U-Boot functions related to DT have a `of_` prefix.
* Now used most embedded-oriented CPU architectures that run Linux: ARC, ARM64, RISC-V, ARM32, PowerPC, Xtensa, MIPS, etc.
* Writing/tweaking a DT is now always necessary when porting Linux to a new board.

# More Details
See this pdf to dive into more details.

[device-tree-101.pdf](https://github.com/user-attachments/files/23100252/device-tree-101.pdf)
