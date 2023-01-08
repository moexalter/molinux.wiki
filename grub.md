_** how to update grub in centos 9**_

1. > $ nano /etc/default/grub 
1. > $ sudo readlink -e /etc/grub2.cfg 
1. > $ sudo grub2-mkconfig --output /boot/grub2/grub.cfg

_** How to Customize the Grub Boot Menu**_

To install grub customizer 
1) On Arch, Manjaro, and compatible distributions, use:
sudo pacman -S grub-customizer

2) On Fedora, you can try:
sudo dnf install grub-customizer

3) On Debian, Ubuntu, and compatible distributions, you can bring it on board with:
sudo apt install grub-customizer

after installation do sudo update-grub