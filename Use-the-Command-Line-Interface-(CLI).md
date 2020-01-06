Connect a USB-RS232 adapter cable to the OBC UART on Connector B (Y-). (Pin 15: Tx, Pin 16: RX)

Start a terminal program (e.g. [Termite](https://www.compuphase.com/software_termite.htm) or [HTerm](http://der-hammer.info/pages/terminal.html) ) and connect to the corresponding COMx of your USB adapter.

Set the UART Values to 115200 Baud / 8 data / 1 Stop / no parity

Send a line terminated with '\n' aka LF.
Output lines will be terminated with '\n' aka LF.

See here for [available Commands](https://github.com/carstenscharlemann/Climb-Obc-Hardwaretest/blob/master/HardwareTests/doc/cli_commands.md)

Have fun 😄 ...