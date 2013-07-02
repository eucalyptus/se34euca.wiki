# Installing Virtual Box and Vagrant on Mac OS X


### Step 1. INSTALL VIRTUAL BOX 4.2.12

https://www.virtualbox.org/wiki/Download_Old_Builds_4_2

Click "OS X hosts  Intel Macs" to download the dmg file


### Step 2. RUN VIRTUAL BOX

After installing Virtual Box, go to the Application folder on your MAC and click on Virtual Box to run it.


### STEP 3. INSTALL VAGRANT

http://downloads.vagrantup.com/tags/v1.2.2

Click on "Vagrant-1.2.2.dmg" to download and install Vagrant.


### STEP 4. SETUP VAGRANT BOX

http://www.vagrantbox.es/

Choose the image below:

  * CentOS 6.4 x86_64 Minimal (VirtualBox Guest Additions 4.2.12, Chef 11.4.4, Puppet 3.1.1)

COMMAND LINES:

vagrant box add centos64minimal http://developer.nrel.gov/downloads/vagrant-boxes/CentOS-6.4-x86_64-v20130427.box

vagrant init centos64minimal

vagrant up


### STEP 5. SSH INTO THE VIRTUAL BOX VIA VAGRANT

vagrant ssh
