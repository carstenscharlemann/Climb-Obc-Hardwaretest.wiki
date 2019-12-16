Some infos how/where the MCU (Eclipse) does take/store username, email and access credentials.

* User/Pwd credentials for GIT-Access

The first time you access git you get asked a Username/password pair, and if I remember correctly there is a checkbox asking ".. Should this be stored in Secure Store ..". If you do this (the first time ever) you are asked to define some 'recovery questions'. This is used to set up the Eclipse provided Storage area for passwords. If you have some troubles becuase there are wrong passwords in ther you can find this at

Windows-Preferences / General-Security-Secure Storage : 

![EclipseSecureStorage](https://user-images.githubusercontent.com/16986510/70934586-82a2f400-203e-11ea-8002-e3dbb8de1902.png)

* The username and the email adress which is shown as comitter in github is a hole different story.

The values are shown in the commit dialog as field "Author:" & "Committer:" in the form "username <email>". This values are generated from available git configs or (if there are no configs at all) this is a value taken from OS(?) To really change this fields you should not enter text here, but generate some git configurations. I did this on "Level User" with the 

Windows-Preferences / Team-Git-Configuration / User Settings Folder : 

![GitUserEmail](https://user-images.githubusercontent.com/16986510/70934773-f8a75b00-203e-11ea-953f-fe6f0acd9a66.png)
