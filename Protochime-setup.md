# Setup of Protochime
This page explains the setup of Protochime in detail, while containing the most important data about the used parts within the experimental setup.

## Overall setup
Protochime as a whole is an array of accelerometers with a data collection system to collect and process the data from the accelerometers. The data is taken by an FPGA connected to an ADC (analog to digital converter). The ADC is connected via a cable to a breakout board, to which 16 input channels can be connected via BMC cables. The BMC inputs are then again connected to the specific cables made for connecting the accelerometers to the power source and the outputs. The power source for the accelerometers is a DC power source, connected via BMC to the part of the accelerometer cable with 2 connections.

## Detailed setup and parts
### FPGA
The FPGA is powered within a specific case. It collects the data from the ADC in the form the corresponding LabView code tells it to do. It is connected directly to the ADC. The orange cable coming from the FPGA (connected to the upper connection of the FPGA frontside should be connected to the PC used to collect the data (in most cases that should be the DAQ).

### ADC
The ADC is powered by the FPGA it is inserted into. It converts the analog input to a digital data version that the FPGA can read and transfer. The possible analog input ranges from -2V to 2V, one should not input voltages significantly higher than that.
The data the ADC transfers to the FPGA is of a format of 14 bit/datapoint. The maximum resolution between two datapoints at the current version (no amplification included) is 4 (digital), which corresponds at the moment to 4*2/(2**16-1)V.