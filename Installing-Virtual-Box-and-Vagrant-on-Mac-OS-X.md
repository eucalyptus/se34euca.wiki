***

**Step 1. INSTALL VIRTUAL BOX 4.2.12**

https://www.virtualbox.org/wiki/Download_Old_Builds_4_2

Click the link **OS X hosts ->  Intel Macs** to download the .dmg installation file for Virtual Box 4.2.12 **

** Last time checked the latest version of Virtual Box had some issues on my Mac

** Step 2. RUN VIRTUAL BOX **

When the installation is complete, go to the **Applications** folder on your Mac and run **Virtual Box**.


### STEP 3. INSTALL VAGRANT

http://downloads.vagrantup.com/tags/v1.2.2

Click the link **Vagrant-1.2.2.dmg** to download and install Vagrant.


### STEP 4. SETUP VAGRANT BOX

http://www.vagrantbox.es/

Recommand the image below for running SE34EUCA:

  * CentOS 6.4 x86_64 Minimal (VirtualBox Guest Additions 4.2.12, Chef 11.4.4, Puppet 3.1.1)

Run the command lines below to setup Vagrant:

`vagrant box add centos64minimal http://developer.nrel.gov/downloads/vagrant-boxes/CentOS-6.4-x86_64-v20130427.box`

`vagrant init centos64minimal`

`vagrant up`


### STEP 5. SSH INTO THE VIRTUAL BOX VIA VAGRANT

`vagrant ssh`
