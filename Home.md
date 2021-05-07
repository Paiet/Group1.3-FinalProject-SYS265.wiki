# Welcome to Group1.3's Final Project Wiki for SYS265!
## Summary
Group 1.3 Members:
* Nicholas Martel
* Sam Guinther
## Build Instructions (Including Steps in Order):
* [Redundant ADDS](https://github.com/Paiet/Group1.3-FinalProject-SYS265/wiki/Redundant-ADDS) - 1
* [Redundant DHCP](https://github.com/Paiet/Group1.3-FinalProject-SYS265/wiki/Redundant-DHCP) - 2 
* [Joining Util, DFS1, and DFS2 to Domain](https://github.com/Paiet/Group1.3-FinalProject-SYS265/wiki/Joining-Util,-DFS1,-and-DFS2-to-Domain) - 1+
* [Ansible](https://github.com/Paiet/Group1.3-FinalProject-SYS265/wiki/Ansible) - 3, 4, 11, 12, 13, 14 
* [Linux-admin group/Sudo availability](https://github.com/Paiet/Group1.3-FinalProject-SYS265/wiki/Linux-Admin-Group-Sudo-Availability) - 6
* [Docker](https://github.com/Paiet/Group1.3-FinalProject-SYS265/wiki/Docker) - 7
* [GPOs](https://github.com/Paiet/Group1.3-FinalProject-SYS265/wiki/GPOs) - 8, 9, 10
## Milestones
* Milestone 1's RVTM and Demonstration Video:
  * [RVTM for Milestone 1](https://github.com/Paiet/Group1.3-FinalProject-SYS265/wiki/RVTM-for-Milestone-1)
* Milestone 2's RVTM and Demonstration Video:
  * [RVTM for Milestone 2 ](https://github.com/Paiet/Group1.3-FinalProject-SYS265/wiki/RVTM-for-Milestone-2) 
* Full RVTMs:  
   * [RVTM for Milestone 1](https://github.com/Paiet/Group1.3-FinalProject-SYS265/wiki/RVTM-for-Milestone-1)
   * [RVTM for Milestone 2](https://github.com/Paiet/Group1.3-FinalProject-SYS265/wiki/RVTM-for-Milestone-2)
   * [RVTM for Milestone 3](https://github.com/Paiet/Group1.3-FinalProject-SYS265/wiki/RVTM-Milestone-3)

## Troubleshooting Tips:
* Scripts may lead to a terrible time for the sudoers privilege
  * You can use a restart and enter grub to re-configure the sudoers file or use pmiko sudoers to access the sudoers file once again
* Absolutely ensure that the permissions are appropriate for your privileged "deployer" account (or password-less ssh won't work for login plus ping with ansible).
  * navigate from your /home/deployer (home directory as deployers user) on all your machine to /home/"deployer"/.ssh and check your privilege of both the /.ssh directory and /authorized_keys file by typing 'ls -la':
    * ensure '/home/deployer/.ssh' has drw---- directory privileges for your deployer account
    * ensure '/home/deployer/.ssh/authorized_keys' file has -rw---- privileges for your deployer account