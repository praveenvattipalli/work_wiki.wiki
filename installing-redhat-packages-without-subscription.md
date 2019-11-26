1. Install redhat linux in machine.
2. now if u want to install any package it asks for subscription, it avoid this follow below steps.

a. insert CD/USB(which redhat bootable image same cd/usb which is used for installing redhat).

b. df -lh

logs:
[microchip@localhost ~]$ df -lh
Filesystem             Size  Used Avail Use% Mounted on
/dev/mapper/rhel-root   50G  3.3G   47G   7% /
devtmpfs                16G     0   16G   0% /dev
tmpfs                   16G   25M   16G   1% /dev/shm
tmpfs                   16G  9.1M   16G   1% /run
tmpfs                   16G     0   16G   0% /sys/fs/cgroup
/dev/sda1             1014M  179M  836M  18% /boot
/dev/mapper/rhel-home  399G   80M  399G   1% /home
tmpfs                  3.2G   36K  3.2G   1% /run/user/1000
/dev/sr0               4.3G  4.3G     0 100% /run/media/microchip/RHEL-7.4 Workstation.x86_64


c. now mount the cd

[root@localhost microchip]#  mount /dev/sr0 /mnt
mount: /dev/sr0 is write-protected, mounting read-only
[root@localhost microchip]#
[root@localhost microchip]#
[root@localhost microchip]#
[root@localhost microchip]# df -lh
Filesystem             Size  Used Avail Use% Mounted on
/dev/mapper/rhel-root   50G  3.3G   47G   7% /
devtmpfs                16G     0   16G   0% /dev
tmpfs                   16G   25M   16G   1% /dev/shm
tmpfs                   16G  9.1M   16G   1% /run
tmpfs                   16G     0   16G   0% /sys/fs/cgroup
/dev/sda1             1014M  179M  836M  18% /boot
/dev/mapper/rhel-home  399G   80M  399G   1% /home
tmpfs                  3.2G   36K  3.2G   1% /run/user/1000
/dev/sr0               4.3G  4.3G     0 100% /mnt
[root@localhost microchip]#

d. now create a file (vi /etc/yum.repos.d/cd.repo)

with below content
[CD]
name = CD
baseurl = file:///mnt
enabled =1
gpgcheck=0



