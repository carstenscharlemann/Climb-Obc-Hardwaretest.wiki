This page is written to use a [NXP Link-2 Programmer](https://www.nxp.com/design/microcontrollers-developer-resources/lpc-microcontroller-utilities/lpc-link2:OM13054) board on a Windows machine.

Pre requisites: You have to have some instance of the NXP tool-chain installed on your computer. If you installed the latest MCUXpresso IDE you should find them at : C:\nxp\MCUXpressoIDE_11.0.1_2563\ide\binaries

* Download the zip file provided with the Software release from this github. (e.g: https://github.com/carstenscharlemann/Climb-Obc-Hardwaretest/releases/tag/V0.1 )

* Connect your OBC JTAG Pins (Side B (Y-)) with the Programmer and connect it via USB to your computer.
* Power up OBC (by providing 3V3 on connector SP-C Side C(X-) PIN 20).
* Extract downloaded release to any directory 'tempdir'. 
* Open a cmdprompt pointing to your 'tempdir'.
* (if you have a different version od MCUXpresso or different instalation location as mentioned above, pls. correct the TOOLS_PATH variable in the first line of provided FlashOBC.bat file!)
* Call the provided FlashOBC.bat

-> OBC should flash its programm and restart.

If you experience any difficulties or observe other/strange behavior with flashing the OBC, 
pls. give feedback here (or open an issue to change the FlashOBC.bat for next releases)! Thx. 👍.
