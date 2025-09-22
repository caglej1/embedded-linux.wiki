# Principle and Solutions
Filesystems are used to organize data in directories and files on storage devices or on the network. The directories and files are organized as a hierarchy.

In UNIX systems, applications and users see a single global hierarchy of files and directories, which can be composed of several filesystems.

Filesystems are **mounted** in a specific location in this hierarchy of directories.
* When a filesystem is mounted in a directory (called mount point), the contents of this directory reflect the contents of this filesystem.
* When the filesystem is unmounted, the mount point is empty again.

This allows applications to access files and directories easily, regardless of their exact storage location.

## mount / umount
`mount` allows to mount filesystems.
* `mount -t type device mountpoint`
    * `type` is the type of filesystem (optional for non-virtual filesystems).
    * `device` is the storage device, or network location to mount.
    * `mountpoint` is the directory where files of the storage device or network location will be accessible.
    * `mount` with no arguments shows the currently mounted filesystems.

`umount` allows to unmount filesystems.
* This is needed before rebooting, or before unplugging a USB key, because the Linux kernel caches writes in memory to increase performance. umount makes sure that these writes are committed to the storage.

Create a mount point, which is just a directory:  
```
$ sudo mkdir /mnt/usbkey
```

It is empty.
```
$ ls /mnt/usbkey
$
```

Mount a storage device in this mount point.
```
$ sudo mount -t vfat /dev/sda1 /mnt/usbkey
$
```

You can access the contents of the USB key.
```
$ ls /mnt/usbkey
docs prog.c picture.png movie.avi
$
```

## Root Filesystem
A particular filesystem is mounted at the root of the hierarchy, identified by `/`  
This filesystem is called the **root filesystem**.

As `mount` and `umount` are programs, they are files inside a filesystem.
* They are **not** accessible before mounting at least one filesystem.

As the root filesystem is the first mounted filesystem, it cannot be mounted with the normal mount command.

It is mounted directly by the kernel, according to the `root=` kernel option

When no root filesystem is available, the kernel panics:  
```
Please append a correct "root=" boot option
Kernel panic - not syncing: VFS: Unable to mount root fs on unknown block(0,0)
```














