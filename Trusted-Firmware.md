# Trusted Firmware
Traditionally, bootloaders are only used during the booting process.
* Bootloader loads operating system, jumps to it, and is discarded.

Modern SoCs have advanced security mechanisms that require running some sort of **trusted firmware.** This firmware is loaded by the bootloader, or part of the boot chain itself. This trusted firmware stays resident after control has been passed to the OS.
* It is stored in a dedicated portion of the DDR, or some specific SRAM, inaccessible from the OS.
* It provides services to the OS, which the OS cannot perform directly
* Can also be responsible for running a secure OS alongside the regular OS (ex. Linux).

# ARM
Modern ARMv7 and ARMv8 processors have 4 privilege levels (Exception Levels):
* EL3, the most privileged, runs secure firmware.
* EL2, typically used by hypervisors, for virtualization.
* EL1, used to run the Linux kernel.
* EL0, used to run Linux user-space applications.

And 2 worlds:
* Normal world, used to run a general purpose OS, like Linux.
* Secure world, to run a separate, isolated, secure operating system and applications. Also called TrustZone by ARM.

EL3 only exists in the secure world.  
EL2 exists in both secure and normal worlds since ARMv8.4, before that EL2 was only in the normal world.  
EL1 and EL0 exist in both secure and normal worlds.

<img width="600" height=auto alt="ARM exception levels and worlds" src="https://github.com/user-attachments/assets/2e4a1997-cfa6-4935-b471-740684ab641e" />

## Interfaces with Secure Firmware
Standardized by ARM.

Services
* Implemented by the secure firmware.
* Called by the operating system.

Prevents the operating system running in normal world from directly accessing critical hardware resources.

PSCI, Power State Coordination Interface.
* Power management related: turn CPUs on/off, CPU idle state, platform shutdown/reset.

SCMI, System Control and Management Interface
* Power domain, clocks, sensor, performance.

Secure firmware implementing these interfaces is
* Mandatory to run Linux on ARMv8.
* Mandatory to run Linux on some ARMv7 platforms, but not all.

<img width="175" height=auto alt="ARM interfaces with secure firmware" src="https://github.com/user-attachments/assets/2c56f581-37fa-484a-bfc6-57ad92bf0e63" />

## TF-A
Trusted Firmware-A (TF-A) provides a reference implementation of secure world software for Armv7-A and Armv8-A, including a Secure Monitor executing at
Exception Level 3 (EL3).

Formerly known as ATF, for ARM Trusted Firmware.

Implements the various standard interfaces that operating systems need from the secure firmware.

Has drivers for the hardware blocks that are not accessed directly by Linux.

Needs to be ported for each SoC.

Depending on the platform, may also need to be ported per board: DDR initialization.

Used on the vast majority of ARMv8 platforms, and on a few recent ARMv7 platforms.

<https://www.trustedfirmware.org/projects/tf-a/>

## Trusted OS, OP-TEE
A trusted operating system can run in the secure world, also called _Trusted Execution Environment_ or _TEE_.

Hardware partitioning between _secure world_ and _normal world_.
* Some hardware resources only available in the secure world, by the trusted OS.

Allows to run trusted applications/services
* Isolated from Linux.
* Can provide services to Linux applications.

Most common open-source implementation: OP-TEE
* Supported by most silicon vendors.

<https://www.op-tee.org/>

## ARM Exception Levels and Worlds Summary Image
<img width="600" height=auto alt="ARM exception levels and worlds summary" src="https://github.com/user-attachments/assets/5142f546-abfd-499d-8055-99f8eb30fda4" />

# RISC-V
Linux-class RISC-V processors have several privilege levels:
* M-mode: machine mode.
* S-mode: level at which the Linux kernel runs.
* U-mode: level at which Linux user-space applications run.

Some specific HW resources are not accessible in S-mode.

A more privileged firmware runs in M-mode.

RISC-V has defined SBI, Supervisor Binary Interface.
* Standardized interface between the OS and the firmware.
* https://github.com/riscv-non-isa/riscv-sbi-doc

OpenSBI is a reference, open-source implementation of SBI.

<https://github.com/riscv-software-src/opensbi>

<img width="200" height=auto alt="RISC-V privilege levels" src="https://github.com/user-attachments/assets/f5001eb1-a0f5-4d8b-a4e9-e1c75b5e1e4f" />
















