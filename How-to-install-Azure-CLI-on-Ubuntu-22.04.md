The Azure command-line interface (Azure CLI) is a set of commands used to create and manage Azure resources.. This procedure will guide you through the installation on Ubuntu 22.04 Server.

> This document assumes that:
> - you installed the Ubuntu 22.04 Server Operating System
> - you are performing these tasks as root
> - you are performing these tasks in order, as some tasks require others to be completed first

### Install required software

```bash
apt-get update
apt-get install ca-certificates curl apt-transport-https lsb-release gnupg
curl -sL https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/microsoft.gpg > /dev/null
AZ_REPO=$(lsb_release -cs)
echo "deb [arch=amd64] https://packages.microsoft.com/repos/azure-cli/ $AZ_REPO main" |     sudo tee /etc/apt/sources.list.d/azure-cli.list
apt-get update
apt-get install azure-cli
```