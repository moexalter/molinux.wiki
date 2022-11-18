_** External disk (usb) not detected in linux**_

1. in CentOS 7
1. Solution:-
1. yum install epel-release -y
1. yum install ntfs-3g -y
1. mount -t ntfs-3g /dev/sdb1 /mnt/newfolder
1. ===============
1. yum install epel-release -y
1. fdisk -l | grep sd
1. yum install ntfs-3g -y
1. mkdir /mnt/passport-wd
1. mount -t ntfs-3g /dev/sdb1 /mnt/passport-wd
1. df -h
