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
* Scripts may lead to a terrible time for the sudoers privilege
  * You can use a restart and enter grub to re-configure the sudoers file or use pmiko sudoers to access the sudoers file once again
* Absolutely ensure that the permissions are appropriate for your privileged "deployer" account (or password-less ssh won't work for login plus ping with ansible).
  * navigate from your /home/deployer (home directory as deployers user) on all your machine to /home/"deployer"/.ssh and check your privilege of both the /.ssh directory and /authorized_keys file by typing 'ls -la':
    * ensure '/home/deployer/.ssh' has drw---- directory privileges for your deployer account
    * ensure '/home/deployer/.ssh/authorized_keys' file has -rw---- privileges for your deployer account