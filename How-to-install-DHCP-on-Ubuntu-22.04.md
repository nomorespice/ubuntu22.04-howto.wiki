Dynamic Host Configuration Protocol (DHCP) is a client/server protocol that automatically provides an Internet Protocol (IP) host with its IP address and other related configuration information such as the subnet mask and default gateway. This procedure will guide you through the installation on Ubuntu 22.04 Server.

> This document assumes that:
> - you installed the Ubuntu 22.04 Server Operating System
> - you are performing these tasks as root
> - you are performing these tasks in order, as some tasks require others to be completed first

### Install required software

```bash
apt install -y isc-dhcp-server
```

### Configure DHCPv4

> - Change the IP information to match your environment

```bash
/usr/bin/mv /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.orig

/bin/cat <<\EOT >/etc/dhcp/dhcpd.conf
subnet 10.1.1.0 netmask 255.255.255.0 {
 range 10.1.1.10 10.1.1.20;
 default-lease-time 86400;
 max-lease-time 86400;
 option routers 10.1.1.1;
 option ip-forwarding off;
 option broadcast-address 10.1.1.255;
 option subnet-mask 255.255.255.0;
 option domain-name-servers 10.1.1.2, 10.1.1.3;
 option domain-name "home.lcl";
 }
   
EOT
```

### Configure DHCPv6

> - Change the IP information to match your environment

```bash
/usr/bin/mv /etc/dhcp/dhcpd6.conf /etc/dhcp/dhcpd6.conf.orig

/bin/cat <<\EOT >/etc/dhcp/dhcpd6.conf
subnet6 fdfd:0:1::/64 {
 range6 fdfd:0:1::a fdfd:0:1::14;
 default-lease-time 86400;
 max-lease-time 86400;
 }
   
EOT

```

### Enable services

```bash
systemctl enable --now isc-dhcp-server.service
systemctl enable --now isc-dhcp-server6.service
```