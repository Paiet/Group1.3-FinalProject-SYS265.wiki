AD GPO:

To start:
- go to each wks and run 
- netsh advfirewall firewall add rule name="Inbound Rule for RDP Port 3389" dir=in action=allow protocol=TCP localport==3389
- to allow 3389


General OU deployment structure:

- Create an organizational unit for the workstations and their users. (Under active directory users and computers, right click left pane and select new -> organizational unit) This can be named whatever you want and will be used to apply different options to users and computers that you add to it. 
- Add said users and computers to the OU. (drag and drop from users and computer, wks1 wks2 mgmt1)
- Open group policy management under tools and create a new group policy. (Right click left pane under desired location for GPO) Here you can link gpos and OUs to have a plethora of options enabled or disabled for desired systems. 

On mgmt1:

- Right click on the GPO you would like to add options to and open the GPO editor

Changing Background Based On OU:
- create ou 
- navigate to the GPO editor
- Go to user configuration -> Administrative templates -> Desktop -> Desktop wallpaper: Enabled (and desktop wallpaper path specified; preferably in a dfs share to ensure it works)

Changing Home Directories:

- In the GPO editor:
- Navigate to Computer Configuration -> Policies -> Administrative -> System -> User Profiles -> Set user home folder and enable it. In this window you have to specify the path, so specify your dfs share you created. (\\group3.local\dfsshare\sys265\%username%)


Allowing Remote Desktop:

- First allow the firewall ports by locating Computer Configuration -> Security Settings -> Windows Defender Firewall with advanced security -> windows defender -> inbound rules 
- From here you go to Computer Configuration -> Policies -> Administrative Templates -> Windows Components -> Remote Desktop Services -> Remote Desktop Session Host -> Connections
-Right click on "Allow users to connect remotely by using Remote Desktop Services" then Edit -> enabled

on each wks: 
- look up sysdm.cpl
- Then under system properties the remote tab enable rdp
(you may have to put in domain user and password)

*Go to the command prompt on MGMT1, W1, and W2 and run the command "gpupdate /force". Then reboot them*