changing the system time

* > > [mo@localhost ~]$ su -
* > > Password: 
* > > [root@localhost ~]# sudo timedatectl set-timezone Asia/Kolkata

* > > [root@localhost ~]# timedatectl
* > >                Local time: Wed 2022-12-21 21:10:48 IST
* > >            Universal time: Wed 2022-12-21 15:40:48 UTC
* > >                  RTC time: Wed 2022-12-21 15:40:48
* > >                 Time zone: Asia/Kolkata (IST, +0530)
* > > System clock synchronized: yes
* > >               NTP service: active
* > >           RTC in local TZ: no

* > > [root@localhost ~]# ls -l /etc/localtime
* > > lrwxrwxrwx. 1 root root 34 Dec 21 21:10 /etc/localtime -> ../usr/share/zoneinfo/Asia/Kolkata

* > > [root@localhost ~]# timedatectl list-timezones (this will list all the timezones)

