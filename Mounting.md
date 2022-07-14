# Introduction
To mount a Windows New Technology File System (NTFS) volume you can use fsntfsmount.

There is support for the following back-ends:

* Dokan library
* fuse
* OSXFuse

To build fsntfsmount see [Building](https://github.com/libyal/libfsntfs/wiki/Building).

# Mounting
To mount the NTFS volume:
```
fsntfsmount image.raw /mnt/fuse
```

To mount the NTFS volume at a certain offset:
```
fsntfsmount -o 20480 image.raw /mnt/fuse
```

This will expose file entries contained in the NTFS volume.
```
/mnt/fuse/$AttrDef
```

If you get the error:
```
No sub system to mount FSNTFS.
```

That means fuse was not detected when building the fsntfstools, check if you have fuse-dev installed and if ./configure is able to detect it.
The last part of the ./configure output shows you this in an overview.

## Obtaining the volume offset
There are several ways to obtain the volume offset.

* Linux fdisk
* mmls of the [SleuthKit](http://www.sleuthkit.org)

### Linux fdisk
On Linux you can run fdisk with the list option (-l):
```
sudo fdisk -l /dev/sda
```

Or directly on a partitioned RAW storage media image file:
```
fdisk -l image.raw
```

## Why is /mnt/fuse not accessible as root
By default fuse prevents root access to the mount point when a NTFS container is mounted.
To enable this functionality first check the fuse documentation.

Make sure the fuse configuration file:
```
/etc/fuse.conf
```

Contains:
```
user_allow_other
```

Pass "allow_root" to the fuse sub system using the fsntfsmount -X option:
```
fsntfsmount -X allow_root image.raw /mnt/fuse
```

# Unmounting
You can unmount /mnt/fuse using umount:
```
umount /mnt/fuse
```

Or fusermount:
```
fusermount -u /mnt/fuse
```

## Windows
At the moment terminate the process running in the console.

# Troubleshooting
First of all make sure to check the output of configure.
If you're seeing something like the following output configure was unable to detect an usable fuse.
```
Building:
   ...
   FUSE support:                                    no
```

On Mac OS X:

* make sure that you only have OSXFuse installed and not another variant, like MacFuse, besides it.
* try adding the C pre processor flags that set the fuse API version, e.g.

```
CPPFLAGS=-DFUSE_USE_VERSION=26 ./configure
```

* if all else fails; file a support issue and attach config.log

On Ubuntu:
```
fusermount – failed to open /etc/fuse.conf – Permission denied
```

Make sure you're part of the group fuse:
```
sudo addgroup <username> fuse
```

If fusermount keeps complaining it cannot open fuse.conf:
```
sudo chmod o+r /etc/fuse.conf
```

