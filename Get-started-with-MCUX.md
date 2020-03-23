The first steps are explained how to start with the MCUX software and the Debug-board

**Get Code** 
* Get a GitHub account
* In MCUX click: File - Import - Git/Projects from Git (Next) - Clone URI (Next)
* Get URI by:  https://github.com/carstenscharlemann/Climb-Obc-Hardwaretest/ - click Clone or Download (green button) - click copy option
* Insert URI in MCUX (Next) - Select branches (Next) - Browse to workspace (Next) - use default option (Import existing Eclipse projects) (Next)

**Work with debug board**
* Plug-in USB connection to board
* Press Debug while project is marked 
* Hardware will be detected (pop-up: probes discovered; connected to target LPC1769 (LPC11U3x CMSIS-DAPv1.0.7) press OK
* In the toolbar press "Resume All Debug sessions" (F8) -> SW is running and LED starts to blink
* Stop with "Terminate All Debug sessions" -> SW continues to run just on board
* Change something (e.g. in main.c -> void MainMain() change iterator and LED blinking frequency). Press debug again and Resume and crosscheck LED frequency

More information at https://github.com/carstenscharlemann/Climb-Obc-Sandbox/blob/master/mddocs/HowTos/SetupMcuxpresso.md

**Tamplate for programming**
A commented code of the general structure can be found under src -> mod -> thr -> thruster.c and thruster.h
* e.g. include code from outside with <> and self written code with "" and global varibels with relative paths
* e.g. Put functions to be used published by other codes into .h file (to be included...)
* Switch boards by in and outcommanding Variables in Global Header File (LPCX [debug board] OBC [OBC board]): "globals.h"

**Create personal branch (Network Graph)**
* Rightclick project (e.g. HardwareTest) -> Team -> Comit
* Window (Git Staging) appears with: Unstaged Changes; Staged Changes; Commit Massage
* Option Author and Comitter should be filled with ID
1. Commit: Local comited to Software (Changes will be considered by option: Restore from local history)
2. Commit and Published: Will appear in GitHub as well  
* Personal branch will be merged with master branch at after pull request (Done with rightclick -> Team -> Merge). 
* To cross check if it can be merged or has to be modifed get latest masterbranch by rightclick -> Team -> Switch to -> master and synchrnise by rightclick -> Team -> Synchronize Workspace

**Get newest verion of SW**
* Find out status of your local SW: 
  * Rightclick project (e.g. HardwareTest) -> Team -> Show in Repository View
  * Find structure at Branches with Local and Remote Tracking
  * Alternativ see new SW: Rightclick project (e.g. HardwareTest) -> Team -> Fetch from upstream
* Select SW version and get it local: 
  * Rightclick project (e.g. HardwareTest) -> Team -> Merge
  * Select from Remote Tracking SW version and merge
  * Dissolve possible conficts (select on version and stage it. e.g. drag and drop to list in bottom part of window similar to commits)
