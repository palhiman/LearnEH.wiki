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
`/etc/hosts` - contains local IP to name mappings;
`/etc/fstab` - used to mount and unmount filesystems;
`/etc/crontab` - contains commands that run on a schedule;
`/etc.rc0.d-rc5.d` - contain commands that run at system startup;
`/etc/netplan` - contains networking information on modern Linux systems;

-  `/var` is the log directory.
- Linux keeps logs of everything happening on the system, such as:
`/var/log/dmesg` - contains kernel-related messages;
`/var/log/syslog` - contains all system messages (look here first when there is an issue);
`/var/log/auth.log` - contains authentication-related logs;
`/var/log/lastlog` - contains a log of all logins to the system;
`/var/log/wtmp` - contains logs of who is currently logged on;

- **`last`** command to see prior logins.
- **`who`** command to read the wtmp logs.
- **`sudo tail -f /var/log/syslog`** command to watch _live syslog messages_.

- combination of `rwx` characters in the directory listing are the permissions associated with each object.
- the permissions on links, directories, and files. Permission is granted to **owners, groups, and everyone**.

- `/usr` directory contains **executables** and **support files**, such as:
`/usr/bin` - where commands are kept and where `/bin` points to;
`/usr/sbin` - where administrative tools are kept (tools that require elevated privileges);
`/usr/lib` - where system libraries are kept (special functions used by other programs);
`/usr/share` - where documentation is kept (e.g., man pages)
`/usr/local` - where admins should compile tools (e.g., using make)


- `/opt` directory is where **un-bundled third-party packages** are installed.

- `/dev` contains list of all _devices_. 
- In Linux _devices_ are treated as **files**. Files under `/dev` are _device files_ and are **not** _human readable_.
- **`sudo fdisk -l`** command return list of all drives.
- same list can be obtained using `**lsblk**` command.
- some interesting "devices" in `/dev` include: `/dev/null`: which is used as _black hole_ to dump unwanted output; `/dev/urandom` used to create _random ascii_.


- `/mnt` short for _mount_, this directory is used to mount other devices such as CDROM or USB.

- `/proc` short for _processes_, this directory contains all the running process of the system in form of directories where each directory represents a process ID (PID).
- `/proc` directory is removed on _system shutdown_ and _recreated_ when system boots up.
- command **`ps -e`** lists all the active running processes.


- `/boot` directory stores important boot files used before the kernel starts any user-mode programs in this directory.





