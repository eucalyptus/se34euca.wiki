### Prerequisite

* Be sure that there is no virtual box instance running
* Be sure that the current working directory does not have the file "Vagrantfile"

### Run Pre-Baked se34euca Image using Vagrant

Run the command lines below to run the pre-baked se34euca image using Vagrant:

`vagrant box add ui-tester https://s3-us-west-2.amazonaws.com/se34euca-vagrant-image/se34euca-vagrant-image-2cdb07b130.box`

`vagrant init ui-tester`

`vagrant up`

`vagrant ssh`

### Run se34euca

Check out the USAGE section of [README.md](https://github.com/eucalyptus/se34euca/blob/master/README.md)

