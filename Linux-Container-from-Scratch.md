## Original Contants 

Part1 https://vimeo.com/115073286
Part2 https://vimeo.com/115628753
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

### Pack

```
$find minimal -print | cpio -o | pbzip2 -c > minimal.cpio.bz2
```

```
root@debian-jessie:/lcfs# find minimal -print | cpio -o | pbzip2 -c > minimal.cpio.bz2
3613 blocks
root@debian-jessie:/lcfs# ls -lh
total 872K
drwxr-xr-x 11 root root 4.0K Aug 10 06:04 minimal
-rw-r--r--  1 root root 865K Aug 10 06:14 minimal.cpio.bz2
```


### CPU limitation

Create Cgroup and set it up.

```
root@debian-jessie:/lcfs# mkdir /sys/fs/cgroup/cpuset/my_cpuset
root@debian-jessie:/lcfs# ls /sys/fs/cgroup/cpuset/my_cpuset
cgroup.clone_children  cpuset.mem_exclusive    cpuset.memory_spread_page  cpuset.sched_relax_domain_level
cgroup.procs           cpuset.mem_hardwall     cpuset.memory_spread_slab  notify_on_release
cpuset.cpu_exclusive   cpuset.memory_migrate   cpuset.mems                tasks
cpuset.cpus            cpuset.memory_pressure  cpuset.sched_load_balance
root@debian-jessie:/lcfs# echo 0 > /sys/fs/cgroup/cpuset/my_cpuset/cpuset.cpus 
root@debian-jessie:/lcfs# echo 0 > /sys/fs/cgroup/cpuset/my_cpuset/cpuset.mems 
root@debian-jessie:/lcfs# echo $$ > /sys/fs/cgroup/cpuset/my_cpuset/tasks
```

Test the limitation

```
$dd if=/dev/urandom of=datafile bs=1M count=100
$time pbzip2 -k -9 datafile 
```

```
root@debian-jessie:/lcfs# dd if=/dev/urandom of=datafile bs=1M count=100
100+0 records in
100+0 records out
104857600 bytes (105 MB) copied, 8.28865 s, 12.7 MB/s
root@debian-jessie:/lcfs# time pbzip2 -k -9 datafile 

real    0m25.407s
user    0m24.900s
sys     0m0.440s
```


### Network

Create a network namcespace

```
root@debian-jessie:/lcfs# ip netns list
root@debian-jessie:/lcfs# ip netns add minimal
root@debian-jessie:/lcfs# ip netns list
minimal
```

Add a eth

```
root@debian-jessie:/lcfs# ip link add eth1 type veth peer name veth1
root@debian-jessie:/lcfs# ip l
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default 
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP mode DEFAULT group default qlen 1000
    link/ether 08:00:27:18:28:8d brd ff:ff:ff:ff:ff:ff
3: veth1: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN mode DEFAULT group default qlen 1000
    link/ether 5a:8c:d3:59:f2:44 brd ff:ff:ff:ff:ff:ff
4: eth1: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN mode DEFAULT group default qlen 1000
    link/ether 8e:c2:a9:32:21:cf brd ff:ff:ff:ff:ff:ff
```

link eth to the namespace
```
root@debian-jessie:/lcfs# ip link set eth1 netns minimal
root@debian-jessie:/lcfs# ip l
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default 
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP mode DEFAULT group default qlen 1000
    link/ether 08:00:27:18:28:8d brd ff:ff:ff:ff:ff:ff
3: veth1: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN mode DEFAULT group default qlen 1000
    link/ether 5a:8c:d3:59:f2:44 brd ff:ff:ff:ff:ff:ff
```

UP and execute something in the namespace

```
root@debian-jessie:/lcfs# ip netns exec minimal ip a
1: lo: <LOOPBACK> mtu 65536 qdisc noop state DOWN group default 
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
4: eth1: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN group default qlen 1000
    link/ether 8e:c2:a9:32:21:cf brd ff:ff:ff:ff:ff:ff
```

In the busybox

```
root@debian-jessie:/lcfs# ip netns exec minimal chroot minimal /bin/sh


BusyBox v1.22.1 (Debian 1:1.22.0-9+deb8u1) built-in shell (ash)
Enter 'help' for a list of built-in commands.

/ # ip a
1: lo: <LOOPBACK> mtu 65536 qdisc noop 
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
4: eth1: <BROADCAST,MULTICAST> mtu 1500 qdisc noop qlen 1000
    link/ether 8e:c2:a9:32:21:cf brd ff:ff:ff:ff:ff:ff

/ # ip l set eth1 up
/ # ip a
1: lo: <LOOPBACK> mtu 65536 qdisc noop 
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
4: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast qlen 1000
    link/ether 8e:c2:a9:32:21:cf brd ff:ff:ff:ff:ff:ff
    inet 10.0.0.3/24 scope global eth1
       valid_lft forever preferred_lft forever
    inet6 fe80::8cc2:a9ff:fe32:21cf/64 scope link 
       valid_lft forever preferred_lft forever
/ # ip r
10.0.0.0/24 dev eth1  src 10.0.0.3
```

Test with ping from hostmachine

```
vagrant@debian-jessie:~$ ip a add 10.0.0.4/24 dev veth2
Cannot find device "veth2"

vagrant@debian-jessie:~$ sudo ip a add 10.0.0.4/24 dev veth1
vagrant@debian-jessie:~$ ping 10.0.0.3
PING 10.0.0.3 (10.0.0.3) 56(84) bytes of data.
64 bytes from 10.0.0.3: icmp_seq=1 ttl=64 time=0.030 ms
64 bytes from 10.0.0.3: icmp_seq=2 ttl=64 time=0.038 ms
64 bytes from 10.0.0.3: icmp_seq=3 ttl=64 time=0.054 ms
```



### yum stack

yum.conf

```
[main]
cachedir=/var/cache/yum
keepcache=1
debuglevel=2
logfile=/var/log/yum.log
exactarch=1
obsoletes=1

[base]
base=CentOS-7 - Base
baseurl=http://192.168.56.1/centos/
mirrorlist=http://mirrorlist.centos.org/?release=7&arch=x86_64&repo=os
gpgcheck=0
enabled=1
```

mk container
```
$mkdir ftp_stack
$yum -c yum.conf --install-root=/lcfs/ftp_stack  install vsftpd
$ip netns exec minimal chroot /lcfs/ftp_stack  /bin/bash
bash-4.2# /sbin/vsftpd 
```

Check the process and port usage
(but the port isn't used
 on hostmachine_
```
vagrant@debian-jessie:~$ pstree
systemd-+-VBoxService-+-{automount}
        |             |-{control}
        |             |-{cpuhotplug}
        |             |-{memballoon}
        |             |-{timesync}
        |             |-{vminfo}
        |             `-{vmstats}
        |-acpid
        |-agetty
        |-atd
        |-cron
        |-dbus-daemon
        |-dhclient
        |-exim4
        |-rpc.idmapd
        |-rpc.statd
        |-rpcbind
        |-rsyslogd-+-{in:imklog}
        |          |-{in:imuxsock}
        |          `-{rs:main Q:Reg}
        |-sshd-+-sshd---sshd---bash---sudo---su---bash---bash
        |      `-sshd---sshd---bash---pstree
        |-systemd-journal
        |-systemd-logind
        |-systemd-udevd
        `-vsftpd
vagrant@debian-jessie:~$ netstat -ltnp
(No info could be read for "-p": geteuid()=1000 but you should be root.)
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 0.0.0.0:111             0.0.0.0:*               LISTEN      -               
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN      -               
tcp        0      0 0.0.0.0:60919           0.0.0.0:*               LISTEN      -               
tcp        0      0 127.0.0.1:25            0.0.0.0:*               LISTEN      -               
tcp6       0      0 :::111                  :::*                    LISTEN      -               
tcp6       0      0 :::22                   :::*                    LISTEN      -               
tcp6       0      0 ::1:25                  :::*                    LISTEN      -               
tcp6       0      0 :::53021                :::*                    LISTEN      - 
```

connect ftp from the hostmachine

```
lftp 10.0.0.3
lftp 10.0.0.3:~> cd pub/
lftp 10.0.0.3:/pub> ls
lftp 10.0.0.3:/pub> ls
-rw-r--r--    1 0        0               0 Aug 10 06:41 a
lftp 10.0.0.3:/pub> 
```

```
bash-4.2# cd /var/ftp/pub/
bash-4.2# ls
bash-4.2# touch a
```

pack it again

```
root@debian-jessie:/lcfs# find ftp_stack -print | cpio -o | pbzip2 -c > ftp_stack.cpio.bz2
645047 blocks
root@debian-jessie:/lcfs# ls -lh 
total 320M
-rw-r--r--  1 root root 100M Aug 10 06:16 datafile
-rw-r--r--  1 root root 101M Aug 10 06:16 datafile.bz2
dr-xr-xr-x 17 root root 4.0K Aug 10 06:36 ftp_stack
-rw-r--r--  1 root root 119M Aug 10 06:43 ftp_stack.cpio.bz2
drwxr-xr-x 11 root root 4.0K Aug 10 06:04 minimal
-rw-r--r--  1 root root 865K Aug 10 06:14 minimal.cpio.bz2
-rw-r--r--  1 root root  262 Aug 10 06:35 yum.conf
```


## splitting a container image into layers with aufs

**Union File System**

TK add the content TK

```
root@debian-jessie:/lcfs# mkdir -p /lcfs/base_stack
root@debian-jessie:/lcfs# yum -c yum.conf --installroot=/lcfs/base_stack install basesystem
```

```
root@debian-jessie:/lcfs# ls base_stack/etc/yum.repos.d/
CentOS-Base.repo  CentOS-CR.repo  CentOS-Debuginfo.repo  CentOS-Sources.repo  CentOS-Vault.repo  CentOS-fasttrack.repo
root@debian-jessie:/lcfs# rm  base_stack/etc/yum.repos.d/*repo                                                             
root@debian-jessie:/lcfs# cp yum.conf base_stack/etc/
```


```
root@debian-jessie:/lcfs# mkdir app_stack 
root@debian-jessie:/lcfs# mkdir tmp_stack
root@debian-jessie:/lcfs# mount -t aufs -obr=/lcfs/app_stack:/lcfs/base_stack none /lcfs/tmp_stack
root@debian-jessie:/lcfs# ls tmp_stack/
bin  boot  dev  etc  home  lib  lib64  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
root@debian-jessie:/lcfs# ls app_stack/
root@debian-jessie:/lcfs# 
```

instlll ftp 

```
root@debian-jessie:/lcfs# yum --installroot=/lcfs/tmp_stack install vsftpd
root@debian-jessie:/lcfs# du -sh base_stack/ app_stack/ tmp_stack/
198M    base_stack/
133M    app_stack/
327M    tmp_stack/
root@debian-jessie:/lcfs# ls app_stack/
dev  etc  root  run  usr  var
```


## hole OS install

```
$mkdir cents-rootfs
$yum -c yum.conf --installroot=/lcfs/cents-rootfs groupinstall core
$chroot cents-rootfs/
$systemd-nspawn --private-network -Dcents-rootfs /sbin/init
```


