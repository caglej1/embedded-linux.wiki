# Host and Target Systems
<img width="620" height=auto alt="Host and Target Systems" src="https://github.com/user-attachments/assets/ea379487-48a7-4b3a-95da-1b0c56265051" />  

# Software Components
## Cross-compilation Toolchain
Compiler that runs on the development machine, but generates code for the target.

## Bootloader
Started by hardware, responsible for basic initialization, loading and executing the kernel.

## Linux Kernel
Contains the process and memory management, network stack, device drivers and provides services to user space applications.

## C Library
Library of C functions.  

Also, the interface between the kernel and user space applications.

## Libraries and Applications
Third-party or in-house.

# Deploying Embedded Linux
Several distinct tasks are needed when deploying embedded Linux in a product:
* Board Support Package development
    * A BSP contains a bootloader and kernel with the suitable device drivers for the targeted hardware.
* System integration
    * Integrate all the components, bootloader, kernel, third-party libraries and applications and in-house applications into a working system.
* Development of applications
    * Normal Linux applications, but using specifically chosen libraries