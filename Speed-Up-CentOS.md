Install cleaning application

1. sudo yum install bleachbit

To delete unnecessary files and programs:

PYTHON
1. sudo yum clean packages
1. sudo yum clean metadata
1. sudo yum clean all

To close or limit the number of programs running in the background:

CSS
1. top

To disable unnecessary startup programs:

bash
1. systemctl list-unit-files --type=service
1. systemctl disable <service_name>

To uninstall or disable unnecessary plugins or extensions:

php
1. yum list installed <package_name>
1. yum remove <package_name>

To use a lightweight desktop environment such as Xfce:

python
###  yum groupinstall "Xfce"

To check and repair disk errors:

bash
1. fsck /dev/sda1

To update your system and applications:

sql
1. yum update

To use a lightweight browser such as Firefox:
1. yum install firefox

To check the disk :

bash
1. df -h

To use performance monitoring tool such as top or htop:

css
1. top
1. htop

Please keep in mind that these are just some examples of commands that can be used to perform the tasks 