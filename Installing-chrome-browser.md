https://linuxways.net/centos/3-ways-to-install-google-chrome-on-centos-8/

> Method 1: Obtain and install Google Chrome using RPM binary link 

> To install Google Chrome using the Chrome repository, you need to implement the following tasks on your system:
> sudo dnf update

> $ sudo dnf install https://dl.google.com/linux/direct/google-chrome-stable_current_x86_64.rpm

> thats all, chrome will get installed

> Method 2: Download and install Google Chrome using the RPM Binary package manually

> If you have enough time, then you can download the RPM binary package for Google chrome by using the following command:

> $ wget https://dl.google.com/linux/direct/google-chrome-stable_current_x86_64.rpm

> To install the above-downloaded rpm package, execute the following command on your terminal:

> $ sudo dnf localinstall google-chrome-stable_current_x86_64.rpm

> You can also install the above ‘.rpm package’ using the graphical environment of your system. For this purpose, go into the ‘Downloads’ directory and right-click on the downloaded package, and ‘Open with the software install’.

