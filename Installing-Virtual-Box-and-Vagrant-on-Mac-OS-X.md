***

### Installing Virtual Box and Vagrant on Mac OS X in 5 Steps

**Step 1. INSTALL VIRTUAL BOX 4.2.12**

https://www.virtualbox.org/wiki/Download_Old_Builds_4_2

Click the link _OS X hosts ->  Intel Macs_ to download the .dmg installation file for _Virtual Box 4.2.12_ **

** Last time checked the latest release (4.2.14) of Virtual Box had issues on my Mac

**Step 2. RUN VIRTUAL BOX**

When the installation is complete, go to the _Applications_ folder on your Mac and run _Virtual Box_.

**STEP 3. INSTALL VAGRANT**

http://downloads.vagrantup.com/tags/v1.2.2

Click the link _Vagrant-1.2.2.dmg_ to download and install Vagrant.

**STEP 4. SETUP VAGRANT BOX**

http://www.vagrantbox.es/

Recommand the image below for installing SE34EUCA:

  * CentOS 6.4 x86_64 Minimal (VirtualBox Guest Additions 4.2.12, Chef 11.4.4, Puppet 3.1.1)

Run the command lines below to setup Vagrant:

`vagrant box add centos64minimal http://developer.nrel.gov/downloads/vagrant-boxes/CentOS-6.4-x86_64-v20130427.box`

`vagrant init centos64minimal`

`vagrant up`

* Check out the wiki page [Running PreBaked se34euca Image using Vagrant](https://github.com/eucalyptus/se34euca/wiki/Running-PreBaked-se34euca-Image-using-Vagrant) if wants to run a pre-baked image of SE34EUCA

**STEP 5. SSH INTO THE VIRTUAL BOX VIA VAGRANT**

`vagrant ssh`
