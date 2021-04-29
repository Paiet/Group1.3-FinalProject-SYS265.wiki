# Welcome to Group1.3's Final Project Wiki for SYS265!
# Summary
Group 1.3 Members:
* Nicholas Martel
* Sam Guinther
# Build Instructions
* [Redundant ADDS](https://github.com/Paiet/Group1.3-FinalProject-SYS265/wiki/Redundant-ADDS)
* [Redundant DHCP](https://github.com/Paiet/Group1.3-FinalProject-SYS265/wiki/Redundant-DHCP) 

# Milestones
* Milestone 1's RVTM and Demonstration Video:
  * [RVTM for Milestone 1](https://github.com/Paiet/Group1.3-FinalProject-SYS265/wiki/RVTM-for-Milestone-1)
* Milestone 2's RVTM and Demonstration Video:
  * [RVTM for Milestone 2 ](https://github.com/Paiet/Group1.3-FinalProject-SYS265/wiki/RVTM-for-Milestone-2) 

* Full RVTMs

# Troubleshooting Tips
* Scripts may lead to a very bad time for sudoers privilege
  * You can use a restart and enter grub to re-configure sudoers file or use pmiko sudoers to access the sudoers file onces again
* Absolutely make sure that permission are appropriate for your privilege "deployer" account (or ansible password-less ssh won't work for login plus ping).
  * navigate from your /home/deployer (home directory as deployers user) on all your machine to /home/"deployer"/.ssh and check your privilege of both the /.ssh directory and /authorized_keys file by typing 'ls -la':
    * make sure '/home/"deployer"/.ssh' has drw---- directory privileges for your deployer account
    * make sure '/home/"deployer/.ssh/authorized_keys' file has -rw---- privileges for your deployer account