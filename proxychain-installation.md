> 1. on centos9 stream i tried below commands
> 1. https://cuongquach.com/install-proxychains-to-hide-real-ip.html

1. [root@localhost ~]# sudo dnf install epel-release -y 
1. [root@localhost ~]# yum install -y git
1. [root@localhost ~]# cd /usr/local/src
1. [root@localhost ~]# git clone https://github.com/rofl0r/proxychains-ng.git
1. [root@localhost ~]# cd proxychains-ng
1. [root@localhost ~]# ./configure && make && make install
1. [root@localhost ~]# make install-config
1. cd to come out of the dir
1. [root@localhost ~]# sudo dnf install tor
1. [root@localhost ~]# service tor start
1. [root@localhost ~]# service tor status
1. [root@localhost ~]# proxychains firefox ndtv.com

> 1. first install tor and start tor
> 1. close the browser first here it is firefox and start using proxy chain
> 3. the good thing is that proxychains keeps on changing my IP address in a dynamic way so that it provides good anonymity. 



