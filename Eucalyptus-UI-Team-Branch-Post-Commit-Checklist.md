# UI Team Branch Commit Checklist

## After Merge Tasks

After merging new code into the team branch, team/console/3.3, a developer is required to perform the following tasks:

### Task 1. Run the automated sequence 'euca-sequence-3.2' on the team branch, team/console/3.3

* This test is to detect and track any regressions in the team branch using newly built Eucalyptus in the up-to-date environment.
  * The test **CI-ui-src-team-branch-00** will be automatically run via Jenkins whenever there is a new commit in team/console/3.3

### Task 2. Run the manual testing on the team branch, team/console/3.3

#### Step 1. Launch a QA test to build the fresh installation of Eucalyptus

  * Run a QA test to build the fresh Eucalyptus from scratch that freezes the machines after running the sequence **build-n-conf-ui-00**
    * Check out the link [http://qa-server/euca-qa/display_test.php?testname=kyo-src-ui-in-dev-01&uid=1004](http://qa-server/euca-qa/display_test.php?testname=kyo-src-ui-in-dev-01&uid=1004) for the test configuration.

#### Step 2. Run the manual test in the list below

This test is to ensure that the main functionality of the user console is intact in the team branch at all time. 

| Item | Test Procedure | Pass/Fail |
|:---:|:-----------------------------------|:----:|
| 1 | Dashboard -> Network & security -> Key pairs -> Create new key pair | | 
| 2 | Dashboard -> Network & security -> Key pairs -> Delete a key pair | | 
| 3 | Dashboard -> Network & security -> Import keypair | | 
| 4 | Dashboard -> Network & security -> Create new security group -> Group created -> Create an empty group | | 
| 5 | Dashboard -> Network & security -> Modify Security group -> Add SSH, HTTP, and ICMP rules | | 
| 6 | Dashboard -> Network & security -> Delete a security group | | 
| 7 | Dashboard -> Network & security -> Create new security group -> Group created -> Create with SSH, HTTP, and ICMP rules enabled | | 
| 8 | Dashboard -> Network & security -> Allocate IP -> Allocate 2 IPs | | 
| 9 | Dashboard -> Launch instance | | 
| 10 | Dashboard -> Images -> Launch instance | | 
| 11 | Dashboard -> Instances -> Terminate instances | | 
| 12 | Dashboard -> Instances -> Launch instance | | 
| 13 | Dashboard -> Instances -> Launch more like this one | | 
| 14 | Dashboard -> Instances -> Associate IP to instance | | 
| 15 | Dashboard -> Instances -> Disassociate IP | | 
| 16 | Dashboard -> Network & security -> IP Addresses -> Associate IP to instance | | 
| 17 | Dashboard -> Network & security -> IP Addresses -> Disassociate IP | | 
| 18 | Dashboard -> Network & security -> IP Addresses -> Release IP to cloud | | 
| 19 | Dashboard -> Storage -> Volumes -> Create volume | | 
| 20 | Dashboard -> Storage -> Volumes -> Create snapshot from volume | | 
| 21 | Dashboard -> Storage -> Snapshots -> Create volume from snapshot | | 
| 22 | Dashboard -> Storage -> Snapshots -> Create Image from snapshot | | 
| 23 | Dashboard -> Storage -> Volumes -> Attach volume to instance | | 
| 24 | Dashboard -> Storage -> Volumes -> Detach volume | | 
| 25 | Dashboard -> Instances -> Attach volume to instance | | 
| 26 | Dashboard -> Instances -> Detach volume | | 

### Google Spreadsheet Checklist Template

The Checklist Template is available here, [https://docs.google.com/a/eucalyptus.com/spreadsheet/ccc?key=0AoM3lBoLzIb-dENlcng1dFAzWmc2OEt4TzNncmNWUVE#gid=0](https://docs.google.com/a/eucalyptus.com/spreadsheet/ccc?key=0AoM3lBoLzIb-dENlcng1dFAzWmc2OEt4TzNncmNWUVE#gid=0)

#### Steps

1. Click on the "File"
2. Click on the option "Make a copy"
3. Rename the template. Ex. "UI post-commit checklist template, Kyo, dfd0ae58, 031913"
4. Fill up the green text boxes in the spreadsheet

## Selenium IDE Test

The test suite of Selenium IDE is available to assist developers to perform the Task 2 above.

### Clone the automated UI test framework from Github
Github link for the UI test framework:
[https://github.com/eucalyptus/se34euca.git](https://github.com/eucalyptus/se34euca.git)

How to clone the framework:

`
git clone https://github.com/eucalyptus/se34euca.git
`

### Selenium IDE

On Selenium IDE, load the test suite **UI-manual-tests** form the directory **selenium_ide_testcase** in the cloned framework.

If you don't have Selenium IDE, you can download it [here](http://docs.seleniumhq.org/download/).

### Selenium IDE Test Cases

  * After cloning the framework, check out the directory **selenium_ide_testcase** for the selenium IDE scripts.
  * The test suite includes 19 tests, and when ran in the "Slow" setting in Selenium IDE, the total test takes about 8 minutes.

UI-manual-tests suite executes the following tests (not necessarily in the order below):

| Item | Testcase |  Description | Checklist | Pass/Fail |
|:---:|:-------------:|:-----------------------------------|:-----------------------|:----:|
| 1 | create-keypair | Creates test-key1 | Verify that the new key 'test-key1' is created. | |
| 2 | import-keypair  | Imports keypair (run key_gen.sh first) | | |
| 3 | delete-keypair | Deletes the first keypair | | |
| 4 | launch-inst-from-images | Launches an instance from the Images landing page | | |
| 5 | launch-inst-from-instances | Launches an instance from the Instances landing page | | |
| 6 | launch-inst-from-dboard | Launches an instance from the dashboard | | |
| 7 | launch-more-like-this | Launches more of the first running instance | | |
| 8 | create-security-group | Creates a security group and adds enable TCP and ICMP rules | | |
| 9 | create-volume | Creates a 1G volume | | |
| 10 | allocate-ip | Allocates an IP address | | |
| 11 | associate-ip-land-inst | Associates first available IP from the Instance landing page to the first instance | | |
| 12 | release-ip-to-cloud | Releases the first un-associated IP to cloud | | |
| 13 | release-ip-while-associated | Releases the first associated IP to cloud | | |
| 14 | attach-volume | Attaches the first available volume to the first running instance | | |
| 15 | detach-volume | Detaches the first attached volume | | |
| 16 | snapshot-from-volume | Creates snapshot from the first volume from the Volumes landing page | | |
| 17 | snapshot-from-snap | Creates a snapshot from the Snapshots landing page | | |
| 18 | snapshot-to-volume | Creates a volume from the first snapshot | | |
| 19 | delete-security-group | deletes the first security group | | |


