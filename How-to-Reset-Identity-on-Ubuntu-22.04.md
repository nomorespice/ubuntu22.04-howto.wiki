This procedure will guide you through the identity reset process on a Ubuntu 22.04 server.

> This document assumes that:
> - you installed the Ubuntu 22.04 Server x64 Operating System
> - you are performing these tasks as root
> - you are performing these tasks in order, as some tasks require others to be completed first

### Reset the systems identity
RHEL 8
> Be sure to modify the following to customize for your environment:
> - HOSTNAME
> - FQDN

```bash
/usr/bin/hostnamectl set-hostname <HOSTNAME.FQDN>
/usr/sbin/logrotate -f /etc/logrotate.conf
/bin/rm -f /var/log/*-???????? /var/log/*.gz
/bin/cat /dev/null > /var/log/wtmp
/bin/cat /dev/null > /var/log/lastlog
/bin/rm -rf /tmp/*
/bin/rm -rf /var/tmp/*
/bin/rm -f ~root/.bash_history
unset HISTFILE
/bin/rm -f /etc/ssh/*key*
/usr/sbin/dpkg-reconfigure openssh-server
/bin/rm -rf ~root/.ssh/
/usr/bin/apt -y update
```
### Reboot the system

```bash
reboot
```