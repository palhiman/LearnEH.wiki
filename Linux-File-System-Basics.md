# Linux File System
- root directory is represented by the / symbol.
- There are no directories above root. 
- Under the root directory are all the folders and files needed to manage and run the Linux OS.
> Files systems act like an **index**
>> **contain information** about **each file and folder**, including the _size_, _attributes_, _location_, _date created/modified_, _last access date_, _ownership_, _permissions_.

![Linuxfs](https://images.contentful.com/kvf8rpi09wgk/5ky617ctkMK2C53PWxxU0l/13cc4ae89bfa5c436eac0b9c3f720fc7/linuxfs_001.png)

+ Most common Linux file system is `ext`(introduced in 1992) and comes in different versions such as _ext2_, _ext3_, _ext4_.
+ _**ext**_ file system uses **index nodes** as data structure to store the information and to point to the file's location in storage.

- A symbolic link is a pointer to another file or directory,
- it s indicated by an “l” (lowercase L) in the directory listing.


- `/bin` directory is where Linux keeps its binaries: command line tools like ls, pwd, cat, more, less, cd, etc. (`/usr/bin/` or /usr/sbin`)

- `/etc` directory contains critical configuration files for the Linux OS
- examples:
`/etc/hosts` - contains local IP to name mappings
`/etc/fstab` - used to mount and unmount filesystems
`/etc/crontab` - contains commands that run on a schedule
`/etc.rc0.d-rc5.d` - contain commands that run at system startup
`/etc/netplan` - contains networking information on modern Linux systems

-  `/var` is the log directory.
- Linux keeps logs of everything happening on the system, such as:
`/var/log/dmesg` - contains kernel-related messages
`/var/log/syslog` - contains all system messages (look here first when there is an issue)
`/var/log/auth.log` - contains authentication-related logs
`/var/log/lastlog` - contains a log of all logins to the system
`/var/log/wtmp` - contains logs of who is currently logged on

- **`last`** command to see prior logins.
- **`who`** command to read the wtmp logs.

- combination of `rwx` characters in the directory listing are the permissions associated with each object.
- the permissions on links, directories, and files. Permission is granted to **owners, groups, and everyone**.



