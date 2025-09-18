# Host vs. Target
### Host
The development workstation, typically a powerful PC.

### Target
The embedded system under development.

---
They are connected by various means:  
* Almost always a **serial line** for debugging purposes.
* Frequently **a networking connection**.
* Sometimes **a JTAG interface** for low-level debugging.

<img width="850" height=auto alt="image" src="https://github.com/user-attachments/assets/053e2c00-5131-4efa-abc3-0519b4a32ccc" />

# Serial Line Communication
A serial line communication program is an essential tool for embedded development. There are multiple options available in Linux:
* Minicom, Picocom, Gtkterm, Putty, screen, mux, tio

Linux typically names serial devices
* ttyUSBx for USB to serial converters.
* ttySx for real serial ports.

Example using picocom: `picocom -b 115200 /dev/ttyUSB0`