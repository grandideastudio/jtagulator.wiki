On-chip debug (OCD) interfaces can provide chip-level control of a target device and are a primary vector used by engineers, researchers, and hackers to extract program code or data, modify memory contents, or affect device operation on-the-fly. Depending on the complexity of the target device, manually locating available OCD connections can be a difficult and time consuming task, sometimes requiring physical destruction or modification of the device.

Designed by [Grand Idea Studio](http://grandideastudio.com), the [JTAGulator](http://jtagulator.com) is an open source hardware tool that assists in identifying OCD connections from test points, vias, or component pads on a target device.

**Features**

* 24 I/O channels with input protection circuitry
* Adjustable target I/O voltage for level translation: 1.4V to 3.3V
* Supported interfaces (as of firmware v1.7): JTAG/IEEE 1149.1, ARM SWD, UART/asynchronous serial
* USB interface (FTDI FT232) for direct connection to host computer (PC, Macintosh, or *nix)

<p align="center"><img width="900" alt="JTAGulator w/ annotation" src="https://user-images.githubusercontent.com/4250259/94349511-c4af8c00-fff9-11ea-8c22-36874b60c48f.jpg"></p>
