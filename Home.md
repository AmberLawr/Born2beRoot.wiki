Welcome to the Born2beRoot wiki!

0. Step: Setting up the virtual machine on virtualbox:
- download the latest Debian distribution

- click on new button in virtualbox and go through the steps with continue
- choose the size of your virtual machine: I chose appr. 12GB
- finish.

- go to settings and select storage
- there you need to make sure that the iso image of Debian is selected
- finish up by clicking the ok button

- your virtual machine can now be started and installed.

1. Step: The installation process:
- choose install without GUI
- choose language and time zones
- enter root password and a username and its password (these pw will be changed later)
- choose the manual installation
- choose the disk partition scsi and select "create new partition"
- build up your partitions as demanded by the pdf with respective storage size: 
- the sda1 partition is for booting, so the bootable flag has to be switched on.
- the sda2 partition with 1k will be created automatically, so skip it.
- the sda5 is logical.

- Next configure the encrypted volumes and choose sda5 with the spacebar key -> done setting up -> finish.
- Next configure the Logial Volume Group by creating a volume group; choose sda5 with spacebar key
- Next create the logical volumes (root, home, var, srv etc.) as demanded by the pdf
- finish.

- setting the mount point for the directories:
- use as: choose ext4 for all directories except for swap.
- for root give it 4GB storage and the rest you can choose
- swap directory will be assigned "swap area"
- for var-log you have to enter manually the directory "/var/log"
- finish partitioning and write changes to the disk

- the last settings consist of installing the MBR as well as selecting the file so you do not have to boot manually each time.
- done. you can start your virtual machine and enter the encryption password to access the terminal.

2. Step: Installing sudo:
- type in the command: "su -" (switch user to root)
- enter the password and type: apt update
- type: apt upgrade
- type: apt install sudo
- next add your normal user to the sudo group by typing: /sbin/usermod -aG sudo <USERNAME>
- using the comman "groups <USERNAME>" you can verify if the group assignment was successful.

3. Step: Install ssh:
- the following are the commands that need to be typed in:
- "sudo apt install openssh-server"
- using "sudo systemctl status ssh" to check whether ssh is active.
- "sudo nano /etc/ssh/sshd_config" to configure the file
- 
