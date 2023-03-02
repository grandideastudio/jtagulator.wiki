All commands are single-byte, ASCII printable values and are *not* case-sensitive. Each command must be terminated with a single `CR` or `LF` (sent by the terminal program when the Enter key is pressed). Some terminal programs send both bytes when the Enter key is pressed, which will cause the JTAGulator to interpret it as two separate key presses.

The main menu displays two categories: 

* [Target Interfaces](#target)
* [General Commands](#general)

When selecting a Target Interface, you will be prompted with a submenu of commands specific to that selected interface.

<a id="target"></a>**Target Interfaces** 

`J` &emsp; [JTAG](#jtag)<br>
`U` &emsp; [UART](#uart)<br>
`G` &emsp; [GPIO](#gpio)<br>
`S` &emsp; [SWD](#swd)<br>
      
<a id="general"></a>**General Commands** 

`V` &emsp; Set target I/O voltage<br>
`I` &emsp; Display JTAGulator version information<br>
`H` &emsp; Display available commands<br>

<a id="jtag"></a>**JTAG Commands** 

`J` &emsp; Identify JTAG pinout<br>
`I` &emsp; Identify JTAG pinout (IDCODE Scan)<br>
`B` &emsp; Identify JTAG pinout (BYPASS Scan)<br>
`R` &emsp; Identify RTCK (adaptive clocking)<br>
`D` &emsp; Get Device ID(s)<br>
`T` &emsp; Test BYPASS (TDI to TDO)<br>
`Y` &emsp; Instruction/Data Register (IR/DR) discovery<br>
`P` &emsp; Pin mapper (EXTEST Scan)<br>
`O` &emsp; [OpenOCD interface](https://github.com/grandideastudio/jtagulator/wiki/OpenOCD)<br>

<a id="uart"></a>**UART Commands** 

`U` &emsp; Identify UART pinout<br>
`T` &emsp; Identify UART pinout (TXD only, continuous)<br>
`P` &emsp; UART passthrough<br>

<a id="gpio"></a>**GPIO Commands** 

`R` &emsp; Read all channels (input, one shot)<br>
`C` &emsp; Read all channels (input, continuous)<br>
`W` &emsp; Write all channels (output)<br>
`L` &emsp; [Logic analyzer (OLS/SUMP)](https://github.com/grandideastudio/jtagulator/wiki/Logic-Analyzer)<br>

<a id="swd"></a>**SWD Commands** 

`I` &emsp; Identify SWD pinout (IDCODE Scan)<br>
`D` &emsp; Get Device ID<br>
