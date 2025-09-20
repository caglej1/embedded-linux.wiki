# Bootloader Role
The bootloader is the first piece of code running by the processor that can be modified by us developers.

The bootloader is code responsible for:
* Basic hardware initialization.
* Loading of an application binary, usually an operating system kernel, from flash storage, from the network, or from another type of non-volatile storage.
* Possibly decompression of the application binary.
* Execution of the application.

Most bootloaders provide a shell or menu: which provides a:
* Menu to select the operating system to load.
* Shell with command to load data from storage or network, inspect memory, perform hardware testing/diagnostics.

# Booting on x86 Platforms
## Legacy BIOS Booting
x86 platforms shipped before 2005-2006 include a firmware called BIOS.
* BIOS = Basic Input Output System.
* Part of the hardware platform, closed-source, rarely modifiable.
* Implements the booting process.
* Provides runtime services that can be invoked - not commonly used.
* Stored in some flash memory, outside of regular user-accessible storage devices.

To be bootable, the first sector of a storage device is “special”.
* MBR = Master Boot Record.
* Contains the partition table [GUID partition table (GPT)]
* Contains up to 446 bytes of bootloader code, loaded into RAM and executed.
* The BIOS is responsible for the RAM initialization.

Due to the limitation in size of the bootloader, bootloaders are split into two stages:
* Stage 1, which fits within the 446 bytes constraint.
* Stage 2, which is loaded by stage 1, and can therefore be bigger.

Stage 2 is typically stored outside of any filesystem, at a fixed offset → simpler to load by stage 1.  
Stage 2 generally has filesystem support, so it can load the kernel image from a filesystem.

<img width="650" height=auto alt="Legacy BIOS booting sequence" src="https://github.com/user-attachments/assets/1f0f5d78-a9d4-41a3-8019-aeef8a621224" />

## UEFI Booting
Starting from 2005-2006, UEFI is the new firmware interface on x86 platforms.
* **Unified Extensible Firmware Interface (UEFI)**
* Describes the interface between the operating system and the firmware.
* Firmware in charge of booting.
* Firmware also provides runtime services to the operating system.
* Stored in some flash memory, outside of regular user-accessible storage devices.

Loads EFI binaries from the EFI System Partition
* Generally a bootloader.
* Can also be directly the Linux kernel, with an EFI Boot Stub.

Special partition, formatted with the FAT filesystem.
* MBR: identified by type 0xEF
* GPT: identified with a specific globally unique identifier.

File **/efi/boot/bootx32.efi, /efi/boot/bootx64.efi**

<img width="650" height=auto alt="UEFI booting sequence" src="https://github.com/user-attachments/assets/ac2c3179-70d8-4b48-9007-3654fc81f02f" />

## ACPI
**Advanced Configuration and Power Interface**

Open standard that operating systems can use to discover and configure computer hardware components, to perform power management, to perform auto configuration, and to perform status monitoring.

Tables with descriptions of the hardware that cannot be dynamically discovered at runtime.

Tables provided by the firmware (UEFI or legacy) and used by the operating system.

# Booting on Embedded Platforms
## ROM Code
Most embedded processors include a ROM code that implements the initial step of the boot process.

The ROM code is written by the processor vendor and directly built into the processor.
* Cannot be changed or updated.
* Its behavior is described in the processor datasheet.

Responsible for finding a suitable bootloader, loading it and running it
* From NAND/NOR flash, from USB, from SD card, from eMMC, etc.
* Well defined location/format.

Generally runs with the external RAM not initialized, so it can only load the bootloader into an internal SRAM.
* Limited size of the bootloader, due to the size of the SRAM.
* Forces the boot process to be split in two steps: first stage bootloader (small, runs from SRAM, initializes external DRAM), second stage bootloader (larger, runs from external DRAM).

<img width="600" height=auto alt="image" src="https://github.com/user-attachments/assets/d1452ee0-ed5b-4391-aa83-8ac4b9531b22" />

### ROM Code Recovery Mechanism
Most ROM code also provide some sort of recovery mechanism, allowing to flash a board with no bootloader or a broken one, usually with a vendor-specific protocol over UART or USB.

Often allows to push a new bootloader into RAM, making it possible to reflash the bootloader.

Some examples of Vendor-specific tools to run on the workstation:
* STM32MP1: STM32 Cube Programmer
* NXP i.MX: uuu
* Microchip AT91/SAM: SAM-BA
* Allwinner: sunxi-fel

Snagboot: new vendor agnostic tool replacing the above ones: <https://github.com/bootlin/snagboot>

# Bootloaders
## GRUB
**_Grand Unified Bootloader_**, from the GNU project.

De-facto standard in most Linux distributions for x86 platforms.

<https://www.gnu.org/software/grub/>

## Syslinux
For network and removable media booting (USB key, SD card, CD-ROM)

<https://wiki.syslinux.org/>  

<https://kernel.org/pub/linux/utils/boot/syslinux/>

## systemd-boot
Simple UEFI boot manager.

Useful alternative to GRUB for UEFI systems: simpler than GRUB.

<https://www.freedesktop.org/wiki/Software/systemd/systemd-boot/>

## shim
Minimal UEFI bootloader. Mainly used in secure boot scenario. It is signed by Microsoft.

<https://github.com/rhboot/shim>

## U-Boot
De-facto standard and most widely used bootloader on embedded architectures: ARM, ARM64, RISC-V, PowerPC, MIPS, and more.

<https://www.denx.de/wiki/U-Boot>

## Barebox
Another bootloader for most embedded CPU architectures: ARM/ARM64, MIPS, PowerPC, RISC-V, x86, etc.

Initially developed as an alternative to U-Boot to address some U-Boot shortcomings:
* kconfig for the configuration like the Linux kernel.
* well-defined device model internally.
* More Linux-style shell interface.
* Cleaner code base.

<https://www.barebox.org/>

# Trusted Firmware












