## Welcome to the Protochime wiki!

If you have not yet done so, take a look at [Dark Matter Direct Detection](https://en.wikipedia.org/wiki/Dark_matter#Direct_detection) for some of the scientific background.

The basic idea for Protochime is to first get an array of [accelerometers](https://en.wikipedia.org/wiki/Accelerometer) on their evaluation boards arranged on a mechanical board. Following this, the accelerometers are connected up with [coaxial cables](https://en.wikipedia.org/wiki/Coaxial_cable) and the signal cables are connected to the [ADC](https://en.wikipedia.org/wiki/Analog-to-digital_converter). The setup is encased in a grounded housing for shielding. Apart from this, a manifold distributes power from the main power supply to the accelerometers and the ADC, preferably with the least noise. With this physical setup, [LabView](https://en.wikipedia.org/wiki/LabVIEW) is the software used to get the ADC capture data. There are two tracks of data: one running at a faster pace for the ADC to get the primary data needed, and one running at a slower pace for secondary data like temperature and humidity.

This next section gives an overview of the parts to be used in the project so far:

Here is [documentation](https://github.com/windchimeproject/Protochime/blob/ReadMeEdits/Achieving%20Best%20Noise%20Performance%20with%20ADXL1002.pdf) to serve as a reference in achieving the best performance with ADXL1005.

# Hardware Components and Corresponding Datasheets
  * [Accelerometers](https://www.analog.com/media/en/technical-documentation/data-sheets/adxl1005.pdf): ADXL1005Z
  * Power Supply: [KEITHLEY 2220-30-1](https://www.tek.com/tektronix-and-keithley-dc-power-supplies/keithley-2220-2230-2231-series) (30V dual)
  * ADC: [NI PXI 5751 ADC](https://www.ni.com/pdf/manuals/374705a.pdf)+ [NI PXI 6951R FPGA](https://www.ni.com/pdf/manuals/373047b.pdf)
# Software
  * [DAQ Setup](https://github.com/windchimeproject/Protochime/wiki/DAQ-Environment-Setup)
  * Fast Data (Digitizing accelerometers at MS/s)
  * Slow Data (Temperature etc. at 1/s)
  * Control Power Supply, developed based on [Keithley 22xx Series Native LabVIEW 2009 Instrument Driver version 1.2](https://www.tek.com/product/2220-30-1-software/keithley-22xx-series-native-labview-2009-instrument-driver-version-12-mod)
# Design Considerations
  * Measuring the speed of sound