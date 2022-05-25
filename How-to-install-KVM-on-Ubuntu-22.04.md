Kernel-based Virtual Machine is a virtualization module in the Linux kernel that allows the kernel to function as a hypervisor. This procedure will guide you through the installation.

> This document assumes that:
> - you installed the Ubuntu 22.04 Operating System
> - you are performing these tasks as root
> - you are performing these tasks in order, as some tasks require others to be completed first

### Install required software

```bash
apt install -y qemu qemu-kvm libvirt-daemon bridge-utils virt-manager virtinst
```

### Configure Permissions

> Grant appropriate USER permissions

```bash
usermod -aG libvirt USER
usermod -aG kvm USER
```

### Reboot to enable service

```bash
reboot
```