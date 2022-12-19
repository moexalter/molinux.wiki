_** External disk (usb) not detected in linux**_

worked in centos 7, 8 and 9 as well

1. yum install epel-release -y
1. fdisk -l | grep sd
1. yum install ntfs-3g -y
1. mkdir /mnt/passport-wd
1. mount -t ntfs-3g /dev/sdb1 /mnt/passport-wd
1. df -h

===========

1. mount -t ntfs-3g /dev/sdb1 /mnt/newfolder 
 