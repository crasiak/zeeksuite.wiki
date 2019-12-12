### Prerequisites

The following tools are needed to build new zeek machines.

#### VirtualBox

VirualBox can be intalled via brew
```
brew cask install virtualbox
```

NB: Mac VirtualBox install:

I had to explicitly allow the installer to complete in System Preferencs >
Security. See the following for [help](https://medium.com/@DMeechan/fixing-the-installation-failed-virtualbox-error-on-mac-high-sierra-7c421362b5b5).


#### Packer

If you're on a Mac you can use [homebrew](https://brew.sh/) to install Packer.
```
brew install packer
```

Or, Packer can be downloaded and installed via the [downloads](https://www.packer.io/downloads.html) page. 

#### Vagrant

If you're on a Mac you can use [homebrew](https://brew.sh/) to install Vagrant.
```
brew cask install vagrant
```

Vagrant binaries can also be downloaded at https://vagrantup.com/downloads

The repo contains Vagrantfile, which has been configured to run the
box file produced by Packer. Run a custom virtual machine by changing the
following line in the Vagrantfile:

```
virtualbox.vm.box = "ubuntu1804-virtualbox.box"
```

#### Ansible

Ansible can be installed with pip.  If you're on a fresh system, pip can be
installed with `easy_install pip` (which assumes you have python installed).
```
pip3 install --user ansible molecule
```

If you already have an Ubuntu 18.04 image you want to use, you can add Zeek
using the included Ansible playbook!

```
cd ansible
ansbile-playbook playbook.yml
```

