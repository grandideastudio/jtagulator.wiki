On-chip debug (OCD) interfaces can provide chip-level control of a target device and are a primary vector used by engineers, researchers, and hackers to extract program code or data, modify memory contents, or affect device operation on-the-fly. Depending on the complexity of the target device, manually locating available OCD interfaces can be a difficult and time consuming task, sometimes requiring physical destruction or modification of the device.

Designed by [Joe Grand](https://joegrand.com) of [Grand Idea Studio](https://grandideastudio.com), the [JTAGulator](http://jtagulator.com) is an open source hardware hacking tool that assists in identifying OCD interfaces from test points, vias, component pads, or connectors of a target device. As of July 2025, this project is maintained and supported by [EXPLIoT](https://expliot.io/jtagulator/).

**Features**

* Detection of JTAG/IEEE 1149.1, ARM SWD, and UART/asynchronous serial
* Direct connection to [sigrok](https://github.com/grandideastudio/jtagulator/wiki/Logic-Analyzer) and [OpenOCD](https://github.com/grandideastudio/jtagulator/wiki/OpenOCD)
* 24 channels with input protection circuitry
* Adjustable target I/O voltage for level translation: 1.4 to 3.3 V
* USB interface (FTDI FT232) for menu-based control from host computer (Windows, macOS, Linux)

<p align="center"><a href="https://user-images.githubusercontent.com/4250259/94349511-c4af8c00-fff9-11ea-8c22-36874b60c48f.jpg"><img width="900" alt="JTAGulator w/ annotation" src="https://user-images.githubusercontent.com/4250259/94349511-c4af8c00-fff9-11ea-8c22-36874b60c48f.jpg"></a></p>
