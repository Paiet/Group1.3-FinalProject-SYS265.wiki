# Starting Setup
* 2 AD Windows Server 2019 Core VMs
  * Hostname: DC01 
    * IP: 10.0.5.6
  * Hostname: DC02
    * IP: 10.0.5.5
* 1 Windows Server 2019 Desktop VM
  * Hostname: MGMT01
    * IP: 10.0.5.20
* 2 Windows 10 Workstation VMs
  * Hostname: WKS01
    * IP: 10.0.5.120
  * Hostname: WKS02
    * IP: 10.0.5.110
  * Preferred DNS Server: 10.0.5.5
  * Alternate DNS Server: 10.0.5.6
## Setting up Redundancy:
1. Set up DC01 using sconfig command
   1. DC01 Primary DNS: 10.0.5.6
   2. DC01 Alternate DNS: 10.0.5.5
2. Set up DC02 using sconfig command
   1. DC02 Primary DNS: 10.0.5.5
   2. DC02 Alternate DNS: 10.0.5.6
3. Select **Add Roles and Features**.
4. Select the **MGMT01** Server (Windows Desktop not Core).
5. Select and install the DNS **Management Tools** in **feature**.
6. Add DC01 and DC02 in the server finder to add to the mgmt box.
7. Make the Domain on DC01 using the commands:
   1. `Add-WindowsFeature AD-Domain-Services(Installs ADDS)`
   2. `Install-ADDSForest -DomainName group11.local -InstallDNS`
   * Go through the options and run this through
   * This sets DC01 as the Domain Controller
8. Add DNS Management tools to MGMT01.
9. Install the Remote Server Administration Tools feature on MGMT01.
## MGMT01 Set DC02 as a Domain Controller
1. In this we would go to the server finder and click on add roles and features then add DNS Server Role. DNS Server Tools
2. Install Active Directory Domain Services on dc2
3. Then in the window it allows you to promote the server to a domain controller
4. ADD it to an existing domain
5. Add the DNS and Global Catalog Services
6. Type in DSRM Password
7. Finish Install wizard with defaults and then Reboot
## Finalize Setup:
1. Set up two domain users with a password.
2. Right click on one user and select Add to Group.
3. Add it to the Domain Admins group.