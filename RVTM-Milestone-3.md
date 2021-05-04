
|  *Name* | *test* | *Expected Result* | *Actual Results*  | *Pass/fail*  |
|---|---|---|---|---|
|  Sam | GPO corporate wallpaper  | wallpaper is loaded  | expected  |  pass |
| Sam  |  check user home folder |  user folder is in dfs |  expected  | pass  |
|  Sam | rdp from wks1 to wks2 vice versa  | rdps  | not expected  |  fail |
|  Nick | Visit the redmine service page from mgmt01 using socket | see site  | not expected  | fail  |
|  Nick |show linux user creation in ansible script  |  created user command will yield successful [ok] message | expected  | pass  |
|  Nick | Check in the windows AD window to see if the samnick account exists in the AD domain | user in ad  | expected  | pass  |
|  Nick | Running ranger --version on ubuntu | Ranger should return a version number  | expected  | pass |
|  Sam |show download of yum package through ansible script | httpd was installed after running script (run download command and show installation) |  expected | pass  |
| Sam| show creation of linux local user through ansible script| show [ok] print in verbose packs.yaml execution| expected| pass|