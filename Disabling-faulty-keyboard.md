_**# 1) Disabling faulty keyboard**_

$ nano /etc/default/grub

add this command i8042.nokbd , it should look exactly like below

GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 quiet splash i8042.nokbd"

$ sudo update-grub 

(grub update will not work in Arch Linux, you have to install yay then it will work)

====
do this in centos 7

$sudo nano /etc/default/grub

just add this line
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash i8042.nokbd"

something like this

GRUB_TIMEOUT=5
GRUB_DISTRIBUTOR="$(sed 's, release .*$,,g' /etc/system-release)"
GRUB_DEFAULT=saved
GRUB_DISABLE_SUBMENU=true
GRUB_TERMINAL_OUTPUT="console"
GRUB_CMDLINE_LINUX="crashkernel=auto rd.lvm.lv=centos/root rd.lvm.lv=centos/swa$
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash i8042.nokbd"
GRUB_DISABLE_RECOVERY="true"

to update grub use below command

Type the following command as root user: sudo grub2-mkconfig -o /boot/grub2/grub.cfg
Reboot your Linux box. sudo reboot