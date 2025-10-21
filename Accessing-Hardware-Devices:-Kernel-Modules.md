# Why Kernel Modules?
Primary reason: keep the kernel image minimal, and load drivers on-demand depending on the hardware detected.
* Needed to create a generic kernel configuration that works on many platforms.
* Used by all desktop/server Linux distributions.

But also useful for:
* Driver development: allows to modify, build and test a driver without rebooting.
* Boot time reduction: allows to defer the initialization of a driver after user-space has started critical applications.

# Module Installation and Metadata
Modules are installed in `/lib/modules/<kernel-version>/`

Compiled kernel modules are stored in **.ko (Kernel Object)** files.

Metadata files:
* modules.dep
* modules.alias
* modules.symbols
* modules.builtin

Each file has a corresponding .bin version, which is an optimized version of the corresponding text file.

## Module dependencies: _modules.dep_
Some kernel modules can depend on other modules, based on the symbols (functions and data structures) that they use.

Example: the `ubifs` module depends on the `ubi` and `mtd` modules.
* `mtd` and `ubi` need to be loaded before `ubifs`

These dependencies are described both in
`/lib/modules/<kernel-version>/modules.dep` and in
`/lib/modules/<kernel-version>/modules.dep.bin`

This file will be used by module loading tools.

## Module alias: _modules.alias_
<img width="900" height=auto alt="Module alias" src="https://github.com/user-attachments/assets/5c46c9d4-b5a7-4d85-9047-908cb897d0ac" />

## Module Utilities
### modinfo
For modules in `/lib/modules`
```
modinfo <module_name>
```

```
modinfo /path/to/module.ko
```

### lsmod
Lists currently loaded kernel modules. Includes:
* The reference count: incremented when the module is used by another module or by a user-space process, prevents from unloading modules that are in-use.
* Dependent modules: modules that depend on us.

Information retrieved through `/proc/modules`

### insmod and rmmod
Basic tools to:
* load a module: `insmod`
* unload a module: `rmmod`

Basic because:
* Need a full path to the module .ko file.
* Do not handle module dependencies.

### modprobe
`modprobe` is the more advanced tool for loading/unloading modules.

Takes just a module name as argument: `modprobe <module-name>`

Takes care of dependencies automatically, using the modules.dep file.

Supports removing modules using `modprobe -r`, including its no longer used dependencies.

## Passing Parameters to Modules
Some modules have parameters to adjust their behavior.

Mostly for debugging/tweaking, as parameters are global to the module, not per-device managed by the module.

Through `insmod` or `modprobe`:

```
insmod ./usb-storage.ko delay_use=0
```

```
modprobe usb-storage delay_use=0
```

`modprobe` supports configuration files: `/etc/modprobe.conf` or in any file in `/etc/modprobe.d/`:

```
options usb-storage delay_use=0
```

Through the kernel command line, when the module is built statically into the kernel:

```
usb-storage.delay_use=0
```

* `usb-storage` is the module name.
* `delay_use` is the module parameter name. It specifies a delay before accessing a USB storage device (useful for rotating devices).
* `0` is the module parameter value.

# Modules in _sysfs_
All modules are visible in `sysfs`, under `/sys/module/<name>`

Lots of information available about each module. For example, the `/sys/module/<name>/parameters` directory contains one file per module parameter.

Can read the current value of module parameters.

Some of them can even be changed at runtime (determined by the module code).

Example:
```
echo 0 > /sys/module/usb_storage/parameters/delay_use
```