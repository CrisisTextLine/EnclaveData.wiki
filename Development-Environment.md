#### Software to Download
* Vagrant - https://www.vagrantup.com/downloads.html
* VirtualBox 5.0 - https://www.virtualbox.org/wiki/Downloads

#### Setup Vagrant Local Management Instance
* Checkout EnclaveData repo: `git clone git@github.com:CrisisTextLine/EnclaveData.git`.
* CD into `EnclaveData/Vagrant` directory, and start up the Vagrant Instance `vagrant up`.
* Once the box is booted, SSH to the box via `vagrant ssh`.
* Create an SSH Key-Pair, via `ssh-keygen`.
* Add the public key along with the username of your choice to the `EnclaveData/ansible/roles/base-os` Ansible Role. Username under `local_admins` var [ here ](https://github.com/CrisisTextLine/EnclaveData/blob/master/ansible/roles/base-os/vars/main.yml). Add the public key file to the files dir [ here ](https://github.com/CrisisTextLine/EnclaveData/tree/master/ansible/roles/base-os/files) with the format `username-id_rsa.pub`. 

#### Setup Test Hosts
* To start development and testing of against individual servers or groups of servers (e.g. LDAP), create a VM in VirtualBox, with the following settings (decide on RAM/CPU/Disk resource based on your needs):
   - Type: Linux, Version: Red Hat (64-bit)
   - Security Policy - Standard System Security Profile
   - Minimal Install
   - Encrypt Base Drive
   - Network & Host Name enabled - DHCP
   - Add 2nd Adapter for SSH from Localhost box