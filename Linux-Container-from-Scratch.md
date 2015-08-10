## Original Contants 

Part1 https://vimeo.com/115073286
Part2 
Slides https://slideshare.net/joshuasoundcloud/linux-containers-from-scratch-velocity-barcelona-2014

### What is Linux Container 

**A logically isolated virtual environment.**

### Strong Points of Linux Container

- Probability
- Isolation
- Transparent

### Technology

- Namespace
  - Network
  - Mount / vfs
  - PID

- CGroup


### Prepare 

Boot Debian 

```
root@debian-jessie:/lcfs# uname -a
Linux debian-jessie 3.16.0-4-amd64 #1 SMP Debian 3.16.7-ckt11-1 (2015-05-24) x86_64 GNU/Linux
```

Install some packages

```
$apt-get install yum systemd busybox-static lftp aufs-tools pbzip2 htop qemu-utils
```

### Busybox container

```
$mkdir -p {minimal,minimal/usr}/{bin,sbin,etc}
$for x in $(busybox --list-full); do ln -s /bin/sh minimal/$x; done
$rm minimal/bin/sh
$cp -f /bin/busybox  minimal/bin/sh
```

```
root@debian-jessie:/lcfs# ls -l minimal/bin/
total 1796
lrwxrwxrwx 1 root root       7 Aug 10 06:00 ash -> /bin/sh
lrwxrwxrwx 1 root root       7 Aug 10 06:00 cat -> /bin/sh
lrwxrwxrwx 1 root root       7 Aug 10 06:00 chgrp -> /bin/sh
lrwxrwxrwx 1 root root       7 Aug 10 06:00 chmod -> /bin/sh
lrwxrwxrwx 1 root root       7 Aug 10 06:00 chown -> /bin/sh
lrwxrwxrwx 1 root root       7 Aug 10 06:00 cp -> /bin/sh
lrwxrwxrwx 1 root root       7 Aug 10 06:00 cpio -> /bin/sh
lrwxrwxrwx 1 root root       7 Aug 10 06:00 cttyhack -> /bin/sh
lrwxrwxrwx 1 root root       7 Aug 10 06:00 date -> /bin/sh
```


```
$systemd-nspawn --private-network -Dminimal /bin/sh
```

```
root@debian-jessie:/lcfs# systemd-nspawn --private-network -Dminimal /bin/sh                                                                                             
Spawning container minimal on /lcfs/minimal.
Press ^] three times within 1s to kill container.
/etc/localtime is not a symlink, not updating container timezone.


BusyBox v1.22.1 (Debian 1:1.22.0-9+deb8u1) built-in shell (ash)
Enter 'help' for a list of built-in commands.

/bin/sh: can't access tty; job control turned off
/ # ps aux
PID   USER     COMMAND
    1 0        /bin/sh
    2 0        {exe} ps aux
/ # ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue 
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
```
