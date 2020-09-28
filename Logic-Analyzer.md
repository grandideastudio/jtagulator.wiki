The JTAGulator can now become a logic analyzer for use with [sigrok](https://sigrok.org), a cross-platform, open source signal analysis software suite. It can be used on the command line with [sigrok-cli](https://sigrok.org/wiki/Sigrok-cli) or as a GUI with [PulseView](https://sigrok.org/wiki/PulseView).

**Usage**

The feature is accessible within the GPIO menu using the `L` command. The JTAGulator will emulate an OLS (Open Logic Sniffer) [SUMP-compatible](http://dangerousprototypes.com/docs/The_Logic_Sniffer%27s_extended_SUMP_protocol) device @ 115.2kbps. It provides a 1024 x 24-channel sample buffer, 1.2MHz maximum sampling rate, and low- and high-level triggers. The JTAGulator's LED will turn RED when it is in the logic analyzer mode and ready to accept OLS/SUMP commands.

Once the logic analyzer mode has been entered, you can close the terminal program and open your preferred sigrok client. The logic analyzer mode will persist across power cycles/disconnection of the JTAGulator and will remember your target voltage setting (VADJ). If you are using the logic analyzer with different targets, be aware that you may need to exit logic analyzer mode and adjust VADJ to allow for proper detection of the logic levels and to prevent damage to your target device. During an acquisition/capture, the JTAGulator's LED will turn YELLOW. 

To exit logic analyzer mode and return to normal JTAGulator functionality, open your terminal program and press `Ctrl-X`. You will be presented with the command prompt (`>`) and the JTAGulator's LED will turn GREEN.

**PulseView**

* Choose `Connect to Device...`
* Select the `Openbench Logic Sniffer & SUMP compatible (ols)` driver
* Select JTAGulator's `Serial Port` and `115200` baud
* Click on `Scan for devices using the driver above`
  * PulseView should detect `JTAGulator with 24 channels`
* Click `OK`

**sigrok-cli**

Replace `<xx>` with your JTAGulator's serial port. See sigrok-cli's [man page](https://sigrok.org/wiki/Sigrok-cli#Manpage) for additional command-line arguments and usage examples.

* Windows: `sigrok-cli.exe --driver=ols:conn=COM<xx>:serialcomm=115200/8n1/dtr=0`
* Linux: `./sigrok-cli-NIGHTLY-x86_64.AppImage --driver=ols:conn=/dev/tty<xx>:serialcomm=115200/8n1/dtr=1`
* macOS: `./sigrok-cli --driver=ols:conn=/dev/tty<xx>:serialcomm=115200/8n1/dtr=1`

**Screenshots**

Select Device | Capture and Decode | Command Line
---       | ---           | --- 
<img width="600" alt="PulseView on macOS 10.15 Select Device" src="https://user-images.githubusercontent.com/4250259/94348206-4948dd00-ffef-11ea-8179-9b99143593c9.png"> | <img width="780" alt="PulseView on Ubuntu 18.04 Async Serial Decode" src="https://user-images.githubusercontent.com/4250259/94348216-5239ae80-ffef-11ea-825f-c4028f5d58cf.png"> | <img width="820" alt="sigrok-cli on Windows 10 Scan and Capture" src="https://user-images.githubusercontent.com/4250259/94348220-5960bc80-ffef-11ea-90c3-4353102117b1.png">

**Known Issues**

JTAGulator has been successfully tested with PulseView 0.5.0 and sigrok-cli 0.8.0 nightly builds on Windows 10, macOS Catalina (10.15), and Ubuntu 18.04 LTS. There are variations in behavior of the PulseView and sigrok-cli clients depending which operating system you use. 

OS        | Tool          | Issue                                                                                                           | Solution   
---       | ---           | ---                                                                                                             | ---
All       | PulseView     | When selecting the JTAGulator within the "Connect to Device" window, the OLS driver will reset the JTAGulator.  | Before starting an acquisition, wait for the JTAGulator's LED to turn RED. 
All       | PulseView     | The OLS driver does not have support for aborting an acquisition while waiting for a trigger event. If the "Stop" button is pressed, PulseView may stop responding or cause erratic behavior and the JTAGulator will remain in its acquisition state. | Restart PulseView or [patch libsigrok](https://github.com/BenGardiner/libsigrok/commit/6d8182b643ae883c20ace79e6de1521035042b56).
All       | PulseView     | If a channel group is re-enabled after being disabled, PulseView will not update the re-enabled channels in subsequent captures ([Bug 1614](https://sigrok.org/bugzilla/show_bug.cgi?id=1614)). | Restart PulseView.
All       | PulseView     | Upon launching, PulseView will automatically scan for any supported devices. Occasionally, this can cause PulseView to incorrectly choose the generic FTDI FT232R USB UART driver. | Disconnect the JTAGulator, restart PulseView, and reconnect the JTAGulator after the automatic scanning is completed. Or, if your OS supports command-line arguments, launch PulseView with the `-D` option to disable automatic scanning.
All       | sigrok-cli    | The OLS driver does not have support for aborting an acquisition while waiting for a trigger event. If sigrok-cli is stopped, the JTAGulator will remain in its acquisition state. | The next time sigrok-cli is run, the JTAGulator will automatically enter the correct state.
Windows   | sigrok-cli    | When trying to run an acquisition, the OLS driver will reset the JTAGulator between the detection and acquisition states. As such, the JTAGulator will miss the commands to start an acquisition and sigrok-cli will wait indefinitely. | Use this recommended command line string to ensure DTR is not asserted: `sigrok-cli.exe --driver=ols:conn=COM<xx>:serialcomm=115200/8n1/dtr=0` It may need to be run twice before the setting sticks.
Linux / macOS     | sigrok-cli    | When trying to run an acquisition, the OLS driver will reset the JTAGulator between the detection and acquisition states. As such, the JTAGulator will miss the commands to start an acquisition and sigrok-cli will wait indefinitely. | Power cycle the JTAGulator, [patch libserialport](https://github.com/BenGardiner/libserialport/commit/1b011060df5579c15bd4e103c2d8afc4d442fd72), or modify hardware to isolate DTR between U1 and C2.

JTAGulator HW Rev. B and earlier may have compatibility issues with certain target devices. This is caused by the front end circuitry (input protection, level translators) affecting the target's signals and preventing them from being properly acquired. See related discussion in [Issue #3](https://github.com/grandideastudio/jtagulator/issues/3) and [Pull Request #30](https://github.com/grandideastudio/jtagulator/pull/30).

If you experience problems not listed here, please visit the official sigrok project [bug list](https://sigrok.org/bugzilla/) before [opening an issue](https://github.com/grandideastudio/jtagulator/issues).
