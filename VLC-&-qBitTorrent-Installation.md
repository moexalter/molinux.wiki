### on centos - VLC Installation 

https://www.videolan.org/vlc/download-redhat.html

for 2nd and 3rd command, just replace 8 by 7 or 9, as per the centos you have example centos 7 or centos 9
  
* su -
* yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm
* yum install https://download1.rpmfusion.org/free/el/rpmfusion-free-release-8.noarch.rpm
* yum install vlc
* yum install vlc-core (for minimal headless/server install)
* yum install python-vlc (optionals)

### on centos - qBitTorrent Installation
https://flathub.org/apps/details/org.qbittorrent.qBittorrent
* CLICK On Install it will download org.qbittorrent.qBittorrent.flatpakref file into downloads folder
* go to download folder and right click on file name it will show "open with software install
* your software application will open, click on install , and after completion click on open, that all
* it can also be done from command line for which you need to install flatpak (refer flatpak installation page)
* flatpak install flathub org.qbittorrent.qBittorrent
* flatpak run org.qbittorrent.qBittorrent


