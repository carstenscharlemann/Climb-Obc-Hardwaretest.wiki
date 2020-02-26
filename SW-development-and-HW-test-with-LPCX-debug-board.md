**Required hardware components**
* Debug board [LPCX-1769](https://github.com/carstenscharlemann/Climb-Obc-Hardwaretest/wiki/Developer-Board-LPCXpresso1769-CD-aka-OM13085)
* A basic breakout board for the FTDI FT232RL USB to serial IC e.g. (available @ FHWN) [SparkFun-DEV09873](https://www.sparkfun.com/products/9873)
* Basic hardware. In particular: cable, pin-hearder, soldering station, plug-in board

**Required software components**
* [MCUX-SW](https://github.com/carstenscharlemann/Climb-Obc-Hardwaretest/wiki/Get-started-with-MCUX)
* GitHub access :) with Climb-Obc-Hardwaretest SW
* HTerm for COM interface (e.g. [Free Download](https://www.heise.de/download/product/hterm-53283))

**Start working**
* If needed get latest [SW verions](https://github.com/carstenscharlemann/Climb-Obc-Hardwaretest/wiki/Get-started-with-MCUX)
* Build project (Project -> Build all) connect debugger board and flash it (Debug your project -> Debug) and start SW with resume
* Use output of debugger board: 
  * Find out [pin assignment](https://www.embeddedartists.com/wp-content/uploads/2018/06/LPCXpresso1769_CD_revD1.pdf). First on sheet 2/5 identify available pins (e.g. for UART connection those with TXD3/RXD3 functionality -> Pin 0 2, Pin 0 3, etc.). Note position of TXD3 in stated sequence. Second find pin position on board on sheet 4/5 (e.g. for UART connection Pin 0 2 -> J2-21, etc)
  * Solder identified pins to cable and cable to pin-header (e.g. though plug-in board)
* Modify software to use pin (src/hw_lpcx/board.c) -> Add pin at "STATIC const PINMUX_GRP_T pinmuxing[]" = ... (e.g. for UART connection pin 0 2 -> (0,2 , ... )). At this position IOCON_FUNCX (X=1,2,...) has to be changed w.r.t the information from sheet 2/5 (for first position X = 1, for second X = 2, etc.)
* Connect breakout board to pin-hearder on the one side and to the PC on the other
* Identify COM with HTerm and run HTerm to verify communication through interface
   * HTerm: select port (identify by disconecting and refreshing (R)), Adapt baud rate (specified in SW) select LF at "Newline at" and "Send on enter"
   * Type commands press enter or "ASend" to send them and recieve data
