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














