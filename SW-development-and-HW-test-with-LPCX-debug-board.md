**Objective**
* Use LPCX board to implement minor SW changes and verify them by connecting the board via UART interfaces to a PC
* Prepare LPCX board to be capable for SW development for the OBC (by connecting sub systems e.g. stacie or thruster to the UART and replace OBC by combination of LPCX and PC)

**Required hardware components**
* Debug board [LPCX-1769](https://github.com/carstenscharlemann/Climb-Obc-Hardwaretest/wiki/Developer-Board-LPCXpresso1769-CD-aka-OM13085)
* A basic breakout board for the FTDI FT232RL USB to serial IC e.g. (available @ FHWN) [SparkFun-DEV09873](https://www.sparkfun.com/products/9873) or any other USB to RS232 adapters.
* Basic hardware. In particular: cable, pin-hearder, soldering station, plug-in board
* Debug: In case board is not visible by PC -> test USB cable. Or edit fimrware if not visible by MCUX ([see Issue](https://github.com/carstenscharlemann/Climb-Obc-Hardwaretest/issues/4). In short: shorten jumper 4 - connect - open in explorere - replace firmware - disconnect - remove jumper.

**Required software components**
* [MCUX-SW](https://github.com/carstenscharlemann/Climb-Obc-Hardwaretest/wiki/Get-started-with-MCUX)
* GitHub access :) with Climb-Obc-Hardwaretest SW ( if you are new here pls. make yourself known to us by adding a comment here: [welcome issue](https://github.com/carstenscharlemann/Climb-Obc-Sandbox/issues/9) )
* HTerm for COM interface (e.g. [Free Download](https://www.heise.de/download/product/hterm-53283))

**Start working**
* If needed get latest [SW verions](https://github.com/carstenscharlemann/Climb-Obc-Hardwaretest/wiki/Get-started-with-MCUX)
* Crosscheck that LPCX is selected instead of OBC [instructions: Switch boards](https://github.com/carstenscharlemann/Climb-Obc-Hardwaretest/wiki/Get-started-with-MCUX)
* Build project (Project -> Build all) connect debugger board and flash it (Debug your project -> Debug) and start SW with resume
* Use output of debugger board: 
  * Find out [pin assignment](https://www.embeddedartists.com/wp-content/uploads/2018/06/LPCXpresso1769_CD_revD1.pdf). First on sheet 2/5 identify available pins (e.g. for UART connection those with TXD3/RXD3 functionality -> Pin 0 2, Pin 0 3, etc.). Note position of TXD3 in stated sequence. Second find pin position on board on sheet 4/5 (e.g. for UART connection Pin 0 2 -> J2-21, etc). In the mentioned pdf 4 Uart interfaces are documented (T/RXD0 to 3) even if all of them except TXD0 can be configured at two different pins. The number (T/RXDn) n corresponds to the initialitation of the UART assignment (e.g. in board.c -> LPC_UARTn)
  * Solder identified pins to cable and cable to pin-header (e.g. though plug-in board). Pin assignment is printed on FTDI breakout and can be found [here] (https://cdn.sparkfun.com/datasheets/BreakoutBoards/FTDI%20Basic-v22-3.3V.pdf)
* Modify software to use pin see Software part (if necessary)
* Connect breakout board to pin-hearder on the one side and to the PC on the other. Be aware to connect RXD to TXD and vice versa. 
* Identify COM with HTerm and run HTerm to verify communication through interface
   * HTerm: select port (identify by disconecting and refreshing (R)), Adapt baud rate (specified in SW) select LF at "Newline at" and "Send on enter"
   * Type commands press enter or "ASend" to send them and recieve data


**Software**
* Add pin to list: 
  * Add pin in list (see above) src/hw_lpcx/board.c -> Add pin at "STATIC const PINMUX_GRP_T pinmuxing[]" = ... (e.g. for UART connection pin 0 2 -> (0,2 , ... )). At this position IOCON_FUNCX (X=1,2,...) has to be changed w.r.t the information from sheet 2/5 (for first position X = 1, for second X = 2, etc.)
* In src/mod/main.c -> void MainInit() outcomment all modules, which are not needed (e.g. keep TimInit [Time], ThrInit [Thruster], CliInit [Command line interface], RtcInit)
* Send commands via uart: 
  * Use InitUart function from src/layer1/UART/uart.h -> e.g. at thruster.c module add #include"..\..\layer1\UART\uart.h". Specify LPC_UART and baud rate. The pin number is defined by the number n (LPC_UARTn) which corresponds to T/RXDn on the board (and the selected pin in board.c)
  * Use initialized Uart to send commends e.g. in ThrInit() [in this case it is just sent once] with predefined function e.g. Chip_UART_SendBlocking.
  * By reading the UART with hterm, the Sended commands will appear
* Next step is to implement functions. Those functions can be called via the send line in HTerm and will return values e.g. clock. 
  * [More information] (https://github.com/carstenscharlemann/Climb-Obc-Hardwaretest/wiki/Use-the-Command-Line-Interface-(CLI))
  * Corresponding SW in cli.c and 
* Usfull MCUX features: 
  * Mark parameter, function, etc. Press F3 to jump to other places where it is used
  * Help option at pre defined functions (e.g. Chip_UART_XXX). Place Curser at position and press stg - space to find out all options, which start with a similar name (in front of curser)
  * Impelment break points by simply clicking into the left bar behind the source code

