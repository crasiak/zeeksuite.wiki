Welcome to the zeeksuite wiki!

### Overview

zeeksuite is a collection of tools to help you get started or maintain an existing
[Zeek](https://zeek.org) install. This repository contains [Packer](https://packer.io) manifests configured to
create an Ubuntu64 18.04 image installed with Zeek running on [VirtualBox](https://virtualbox.org).

Zeek is installed from source with [Ansible](https://ansible.com). The virtual machine the script 
produces has been configured in standalone mode. cluster mode is optional. 
Zeek is configured to listen to the 'eth0' which has been made promiscuous mode 
for collection. A mirror port setup is in the works.

The Ansible Zeek role should install on any existing Ubuntu 18.04 virtual
machine.

It'll be a bit free-form for now, but will try to cross-link
