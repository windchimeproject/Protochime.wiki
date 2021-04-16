Shengchao, Feb. 2021

**More Notes (Updated Apr.2021)**

Need more packages for Arduino. 
* Arduino IDE (software)
* LINX,  (this will be available inside VI package manager, open VI package manager and search for it, double click on it. You will reach to an installation window. Click install button visible to you in that window.)
* LabVIEW Interface for Arduino, this will be available inside VI package manager, open VI package manager and search for it, double click on it. You will reach to an installation window. 
See more on [Interfacing LabVIEW With Arduino](https://circuitdigest.com/microcontroller-projects/arduino-labview-interfacing-tutorial)

**Important notes (Updated Mar,2021)**:

* For the PXI7951R module, it is required to use 32-bit Labview Main Program and FPGA addons. Please use the one in "Labview2020 (32-bit)" folder and check appropriate packages for installation.

* During installation, uncheck **The JKI VI Package Manager**, to avoid the **NI-vipm** error.


Here we document how to set up the software environment needed for Protochime. The operations ARE **redundant** but working, so if you find steps that can be skipped, feel free to edit this note. 

The software installation mainly follows [Cassie's note](http://www.physics.purdue.edu/darkmatters/doku.php?id=modulation:daq:installation).
<del>The 2012 version of installation files is located on the Gutenberg server in the folder “darkmatters\modulation\Labview installation files”. The disk can be mounted to the new system that needs for installation. Install **everything** there with 2012 version first. </del> No need for it if you install 2020 32-bit verion first. 

Then we install the required modules for the PXI system (currently in 2020 version, also in that folder), in this order:
* **Labview development**
* NI VISA (needed to support the KEITHLEY2220-30-1 power supply)
* NI Drivers
* FPGA module
* Real time module
* NI-FlexRio
* NI-DAQmx
* NI-Scope
* Xilinx compile tool
* NI-FGEN

The reason for using the 2020 version is that it is better for setting dependencies. When installing the Labview main package, you can check perks (like NI-Scope, NI-FGEN) without having to install them again. 

After installation of all software packages and drivers, use NI-MAX to check. Especially, check 'software' and 'Device and Interfaces' to make sure the ADC (COM port) and power supply (USB port) are online. 

Finally, activate all Labview products using Purdue site activation key after reboot. Open up Labview, go to 'help'->'Active LabVIEW Components' to launch "NI License Manager". Everything should have a green light after activation.  Since this is a public wiki, refer to Cassie's note for the key to use. 

Congratulations, you are now ready for Protochime! 