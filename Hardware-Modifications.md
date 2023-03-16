*The following information is intended for advanced users. The modifications described here are unsupported and may cause damage to your JTAGulator. Attempt at your own risk!*

- - - - - -

The JTAGulator's front-end circuitry (level translators, diodes, and series resistors) is meant to provide over-voltage protection from input signals coming from the target system and to provide the correct logic levels for both the target (output) and the JTAGulator (input) in cases where they vary. While the JTAGulator is compatible with many targets, it is nearly impossible to predict the design and configuration of every one that exists. In some cases, the JTAGulator HW Rev. B and earlier cannot communicate properly with the target. This is caused by the front-end circuitry conflicting with the target and improperly affecting the signal levels (output) and detection (input) results. These issues are most notable on SWD-based targets, but can also exist on those with JTAG and/or UART interfaces. 
  
Discussion can be found in [Issue #3](https://github.com/grandideastudio/jtagulator/issues/3) and [Pull Request #30](https://github.com/grandideastudio/jtagulator/pull/30). Refer to the [schematic](http://www.grandideastudio.com/wp-content/uploads/jtagulator_schematic.pdf) and [assembly drawing](http://www.grandideastudio.com/wp-content/uploads/jtagulator_assembly.pdf), if needed.                     

<p align="center"><a href="https://user-images.githubusercontent.com/4250259/220521888-c4f56739-dcb2-4436-82e4-3fba869fa762.jpg"><img width="700" alt="JTAGulator Front-End Circuitry" src="https://user-images.githubusercontent.com/4250259/220521888-c4f56739-dcb2-4436-82e4-3fba869fa762.jpg"></a></p>

There are two modification options:

1. [Changing the series resistor values](#sr)
2. [Replacing the level translators with resistor arrays](#lt)

Changing the series resistor values ([1.](#sr)) is the easiest of the two options and should be sufficient in most cases at the expense of having reduced over-voltage protection. Modifying *both* the series resistors and level translators ([2.](#lt)) will result in the most improved target compatibility at the expense of a fixed logic level voltage of 3.3 V and possible crosstalk between channels. The level translators should only be replaced if the series resistor values are changed, as well. 

You can make the modifications on any group of 8 channels (0-7, 8-15, 16-23) depending on which components you replace. It's recommended to leave at least one group in the original JTAGulator configuration in case you need it in the future. After the desired modifications are completed, verify that the JTAGulator channels still function as expected by following the [test procedure](http://www.grandideastudio.com/wp-content/uploads/jtagulator_testproc.pdf).

<a id="sr"></a>**Series Resistors**

The JTAGulator contains a 1 kΩ series protection resistor and [NUP4302MR6 Schottky diodes](https://www.onsemi.com/pdf/datasheet/nup4302mr6.pdf) on each of the 24 channels. They are used together to clamp any over-voltage signal coming from the target and reduce its current to an acceptable value. However, if the target contains strong (< 4.7 kΩ) pull-up or pull-down resistors on its input lines, the resistor/voltage divider formed with the series protection resistor could prevent signals by the JTAGulator from meeting the target's logic level threshold. 
 
<p align="center"><a href="https://user-images.githubusercontent.com/4250259/220479066-7dcb7e70-02c0-488d-a7e9-ab5773b54160.jpg"><img width="850" alt="JTAGulator Over-Voltage Protection Circuitry" src="https://user-images.githubusercontent.com/4250259/220479066-7dcb7e70-02c0-488d-a7e9-ab5773b54160.jpg"></a></p>

In some cases, you can increase the JTAGulator's target I/O voltage (`VADJ`) and/or reduce the target's power supply voltage (if you're connecting directly to the chip and not through a voltage regulator) in order to improve target compatibility. In other cases, you may need to reduce the value of the series protection resistors which, in turn, will reduce the effect of the resistor/voltage divider. 

Replacing R11, R12, and R13 with 10 Ω resistor arrays ([Bourns 4816P-1-100LF](https://www.digikey.com/en/products/detail/bourns-inc/4816P-1-100LF/2566200)) will allow for stronger pull resistors on a target board (2.2 kΩ ~ 1 kΩ or less depending on the target's logic level thresholds), but will reduce the maximum allowable input signal voltage on each channel from the original `VADJ` + 10 V down to only `VADJ` + 0.5 V. Any input voltages above the maximum allowable may cause damage to the JTAGulator's protection diodes or level translators.

Original series protection resistors | Modified series protection resistors
---          | ---
<a href="https://user-images.githubusercontent.com/4250259/220521929-ebb6cb8e-9e4a-4d84-8744-825e85a94e52.jpg"><img width="200" alt="Original Protection Resistors" src="https://user-images.githubusercontent.com/4250259/220521929-ebb6cb8e-9e4a-4d84-8744-825e85a94e52.jpg"></a> | <a href="https://user-images.githubusercontent.com/4250259/223227716-ec096a8f-0fbd-4714-be33-bd0945f4c638.jpg"><img width="200" alt="Modified Protection Resistors" src="https://user-images.githubusercontent.com/4250259/223227716-ec096a8f-0fbd-4714-be33-bd0945f4c638.jpg"></a> <br> Note: all 3 groups of 8 channels (0-7, 8-15, 16-23) are modified here. <br> We recommend that you keep 1 of 3 unmodified.

<a id="lt"></a>**Level Translators**

The JTAGulator contains [TXS0108E level translators](https://www.ti.com/product/TXS0108E) to support a range of target I/O voltage levels (1.4 to 3.3 V). The level translators are bidirectional and the automatic direction sensing capability of these translators occasionally conflicts with the target's pull resistors and/or other signal characteristics that are outside of our control. 

Replacing the level translators with resistor arrays will essentially create a direct connection between the JTAGulator's Propeller microcontroller and the target (besides the combined resistance of the resistor arrays). This modification should only be performed in conjunction with [replacing the series resistors](#sr).

A downside to the removal of the level translators is that the JTAGulator's I/O channels may not have a defined idle state (may be left 'floating') unless there are pull resistors on the target. This may cause the channels to be more susceptible to external interference, such as crosstalk or body capacitance, and can result in unpredictable data when a channel is configured as an input. Additionally, the modification will result in fixed 3.3 V logic levels for all channels. The JTAGulator's target I/O voltage (`VADJ`) setting will be ignored and you will *not* have the capability to adjust the I/O voltage for targets that require lower voltage levels. 

This modification requires replacing U9, U12, and U15 with 100 Ω ([Vishay VSSR1603101JUF](https://www.digikey.com/en/products/detail/vishay-thin-film/VSSR1603101JUF/1866888)) or less resistor arrays. This is not a trivial task, as the packages and pinouts are not direct replacements. The original level translators are in a TSSOP-20 package while the replacement resistor arrays are SSOP-16.

First, physically remove pins 8 and 9 of each resistor array. Then, align the array so that pin 1 of the array sits on pin 3 of the PCB footprint. Doing so avoids connecting resistors between VCCA-VCCB and TXSOE-GND. You'll lose the use of channels 0, 8, and/or 16, depending on which of the level translators are replaced. Finally, solder the resistor array onto the footprint ensuring there are no short circuits between the pins.

Original level translators | Level translator replaced w/ resistor array
---          | ---
<a href="https://user-images.githubusercontent.com/4250259/220521958-13da3983-6f39-4eea-843b-11ff63a99b69.jpg"><img width="200" alt="Original Level Translators" src="https://user-images.githubusercontent.com/4250259/220521958-13da3983-6f39-4eea-843b-11ff63a99b69.jpg"></a> | <a href="https://user-images.githubusercontent.com/4250259/222302473-4870a87e-3fc9-493e-9625-0e6204222527.jpg"><img width="318" alt="Level Translator Replaced w/ Resistor Array" src="https://user-images.githubusercontent.com/4250259/222302473-4870a87e-3fc9-493e-9625-0e6204222527.jpg"></a> 

- - - - - -

**tl;dr**

For improved JTAGulator target compatibility at the expense of having reduced over-voltage protection:

- Replace R11, R12, and R13 with 10 Ω ([Bourns 4816P-1-100LF](https://www.digikey.com/en/products/detail/bourns-inc/4816P-1-100LF/2566200)) resistor arrays

For situations where direct connection to the target is desired at the expense of being limited to signal levels of 3.3 V and potential exposure to external interference:

- Replace U9, U12, and U15 with 100 Ω ([Vishay VSSR1603101JUF](https://www.digikey.com/en/products/detail/vishay-thin-film/VSSR1603101JUF/1866888)) or less resistor arrays as described [above](#lt) (this modification should only be performed in conjunction with the series resistor replacement)
