_**# 1) Disabling faulty keyboard**_

$ nano /etc/default/grub

add this command i8042.nokbd , it should look exactly like below

GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 quiet splash i8042.nokbd"

$ sudo update-grub 

(grub update will not work in Arch Linux, you have to install yay then it will work)

====
to update the grub file in centos 7

Type the following command as root user: sudo grub2-mkconfig -o /boot/grub2/grub.cfg.
Reboot your Linux box. sudo reboot