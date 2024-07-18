_**# 1) Disabling faulty keyboard**_

$ nano /etc/default/grub

add this command i8042.nokbd , it should look exactly like below

GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 quiet splash i8042.nokbd"

$ sudo update-grub 

==================
ARCH LINUX
sudo nano /etc/default/grub
remember remove double quotation sign that is after loglevel=3 and add quiet splash i8042.nokbd"
below command for grub update
sudo grub-mkconfig -o /boot/grub/grub.cfg

=========================
do this in centos 7

$sudo nano /etc/default/grub

just add this line
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash i8042.nokbd1`q1`"

something like this

1. > GRUB_TIMEOUT=5
1. > GRUB_DISTRIBUTOR="$(sed 's, release .*$,,g' /etc/system-release)"
1. > GRUB_DEFAULT=saved
1. > GRUB_DISABLE_SUBMENU=true
1. > GRUB_TERMINAL_OUTPUT="console"
1. > GRUB_CMDLINE_LINUX="crashkernel=auto rd.lvm.lv=centos/root rd.lvm.lv=centos/swa$
1. > GRUB_CMDLINE_LINUX_DEFAULT="quiet splash i8042.nokbd"
1. > GRUB_DISABLE_RECOVERY="true"

to update grub use below command

1. Type the following command as root user: 
1. sudo grub2-mkconfig -o /boot/grub2/grub.cfg
1. Reboot your Linux box. sudo reboot

and in centos 9 stream the below command worked
* [root@localhost ~]# sudo grub2-mkconfig -o /boot/grub2/grub.cfg
* Generating grub configuration file ...
* Adding boot menu entry for UEFI Firmware Settings ...
* done
* [root@localhost ~]# 
