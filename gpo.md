AD GPO:

To start:

- Create an organizational unit for the workstations and their users. (Under active directory users and computers, right click left pane and select new -> organizational unit)
- Add said users and computers to the OU. (drag and drop from users and computer, or create new)
- Open group policy management and create a new group policy. (Right click left pane under desired location for GPO)

Next:

- Right click on the GPO you would like to add options to and open the GPO editor

Changing Background Based On OU:

- navigate to the GPO editor
- Go to user configuration -> Administrative templates -> Desktop -> Desktop wallpaper: Enabled (and desktop wallpaper path specified; preferably in a dfs share to ensure it works)

Changing Home Directories:

- Navigate to Computer Configuration -> Policies -> Administrative -> System -> User Profiles -> Set user home folder and enable it. In this window you have to specify the path, so specify your dfs share you created. (\\group3.local\dfsshare\sys265\%username%)


Allowing Remote Desktop:

- First allow the firewall ports by locating Computer Configuration -> Security Settings -> Windows Defender Firewall with advanced security -> windows defender -> inbound rules 
