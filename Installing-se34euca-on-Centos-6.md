
## Prerequisite

Have a freshly installed CentOS 6 image.

Check out the wiki https://github.com/eucalyptus/se34euca/wiki/Installing-Virtual-Box-and-Vagrant-on-Mac-OS-X on how to setup Vagrant/Virtual Box on your Mac
 

## Installing se34euca**

** Instructions below are based on Vagrant virtual image:
  * CentOS 6.4 x86_64 Minimal (VirtualBox Guest Additions 4.2.12, Chef 11.4.4, Puppet 3.1.1)

### Step 1. SSH into the CentOS 6 image

`vagrant ssh`

### Step 2. Update the image

`sudo yum -y update`
`sudo reboot`

SSH back in after the reboot
 
`vagrant ssh`

### Step 3. Clone se34euca

`cd ~`
`sudo yum -y install git`
`git clone https://github.com/eucalyptus/se34euca.git`

### Step 4. Run se34euca Installer for CentOS

`cd ./se34euca`
`cd ./etc`
`./installer_se34euca_centos.py`

### Step 5. Set up the runtime environment for se34euca

`export PYTHONPATH=$PYTHONPATH:/home/vagrant`
`export DISPLAY=:0`

** PYTHONPATH should be the parent directory of ./se34euca

### Step 6. Run se34euca

`./runtest_volume.py -i 10.111.5.65 -p 8888 -a ui-test-acct-00 -u user00 -w mypassword1 -t create_volume`


