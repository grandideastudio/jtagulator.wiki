**This page is a work-in-progress!**

1. Where can I find the most up-to-date design documentation?

    Complete engineering documentation, including schematic, bill-of-materials, PCB files, assembly drawing, functional test procedure, demonstration code, and videos, is available from [jtagulator.com](http://www.jtagulator.com).

    For full operational details, subsystem functionality, background on supported interfaces, and product limitations, refer to the *JTAGulator: Assisted Discovery of On-Chip Debug Interfaces* [slide presentation](http://www.grandideastudio.com/wp-content/uploads/jtagulator_slides.pdf).

    To obtain the latest official version of firmware, please visit the [github repository](https://github.com/grandideastudio/jtagulator). Here's [a video](https://youtube.com/watch?v=xlXwy-weG1M) demonstrating the firmware update process.

    JTAGulator was developed using the [Parallax Propeller Tool version 1.3.2](https://www.parallax.com/downloads/propeller-tool-software-windows-spin-assembly). If you wish to compile code or contribute to the JTAGulator project, we recommend using this software.

1. I built my own JTAGulator and...

    While the JTAGulator is [open source](https://creativecommons.org/licenses/by/3.0/us/) and intended for easy assembly, modifications, and sharing, we unfortunately are unable to provide hardware support for any JTAGulator unit not purchased from [Parallax](https://www.parallax.com) or their [authorized distributors](https://parallax.com/company/distributors). Given the inconsistencies of build skill, component sourcing, and PCB fabrication quality, there are simply too many unknowns to remotely solve hardware problems.

1. Why do I get different responses for IDCODE Scan or BYPASS Scan on repeated tries?

    The response you're seeing is when the JTAGulator thinks it found a result (e.g, the data it sees matches the requirements of that particular scan). Since the JTAGulator enumerates though all possible pin permutations for a given set of channels and may be setting the state of pins whose function on the target are unknown, the system could respond in a way that fools the JTAGulator into thinking it's found a possible pinout. The JTAGulator is an assistive tool and will sometimes require human intervention to determine proper results from a number of false positives.

1. My JTAGulator isn't detecting anything

    JTAGulator strives to support as many target devices as possible, but there are a number of reasons the tool may not work:

    * Not all pins required for the desired interface are connected to the JTAGulator
    * Interface is not being properly enabled (e.g., other pins are required to put the target in the correct state, security feature preventing access to the interface, or the interface is disabled in firmware)
    * Signaling mismatch (e.g., incorrect voltage levels/VADJ setting, pull-up or pull-down resistors on target are too strong; less than 4.7kΩ may result in a signal voltage lower than what the JTAGulator's input pins can recognize)
    * Interface is physically disconnected (e.g., traces have been cut or resistors removed between the target connector/test points and the rest of the system)
    * No supported interface exists (e.g., the target chip does not have JTAG, SWD, or UART)
    * Abnormal target behavior due to "fuzzing" unknown pins (e.g., the target may enter an unknown/unexpected state due to the manipulation of the target's pins via the JTAGulator). 

    Double check your connections between the JTAGulator and target device. Ensure that there is a GND connection between the devices and that VADJ is not connected to the target. Additionally, be sure to read through the [closed issues](https://github.com/grandideastudio/jtagulator/issues) at our GitHub repository in case someone has already encountered and solved a similar problem.

1. It still doesn't work...

    If you're unable to solve your problem after studying the available resources, you may contact [Parallax technical support](email:support@parallax.com) or open a [new issue](https://github.com/grandideastudio/jtagulator/issues) at our GitHub repository. Please provide as much information as possible about your environment, including a description of your target hardware, high-resolution photos showing connections/wiring, and screenshots or log files showing JTAGulator output.

    
