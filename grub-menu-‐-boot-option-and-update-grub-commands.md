_** how to update grub in centos 9**_

IF YOU WANT TO CHANGE THE BOOT ORDER IN BOOT MENU , EX. WINDOWS 1st

1. Start by creating a backup of the config file with the following command:

> sudo cp /etc/default/grub /etc/default/grub.bak

2. Change the value of the GRUB_DEFAULT line according to your current boot menu order. Setting it to 0 will set the first entry on the list as the default, 1 will set the second entry as the default, and so on.
by default i saw GRUB_DEFAULT=save in centos9, change if to GRUB_DEFAULT=3, if Windows option is 4

> $ nano /etc/default/grub 

3. Press CTRL + O, then Enter to write out the changes to the config file.
Then, press CTRL + X to exit nano.
Finally, update GRUB with 

> $ sudo readlink -e /etc/grub2.cfg 
> $ sudo grub2-mkconfig --output /boot/grub2/grub.cfg


_** How to Customize the Grub Boot Menu**_

To install grub customizer 
1) On Arch, Manjaro, and compatible distributions, use:
sudo pacman -S grub-customizer

2) On Fedora, you can try:
sudo dnf install grub-customizer

3) On Debian, Ubuntu, and compatible distributions, you can bring it on board with:
sudo apt install grub-customizer

after installation do sudo update-grub