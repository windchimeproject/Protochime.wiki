# Setup of Protochime
This page explains the setup of Protochime in detail, while containing the most important data about the used parts within the experimental setup.

## Overall setup
Protochime as a whole is an array of accelerometers with a data collection system to collect and process the data from the accelerometers. The data is taken by an FPGA connected to an ADC (analog to digital converter). The ADC is connected via a cable to a breakout board, to which 16 input channels can be connected via BMC cables. The BMC inputs are then again connected to the specific cables made for connecting the accelerometers to the power source and the outputs. The power source for the accelerometers is a DC power source, connected via BMC to the part of the accelerometer cable with 2 connections.

## Detailed setup and parts
### FPGA
The FPGA is powered within a specific case. It collects the data from the ADC in the form the corresponding LabView code tells it to do. It is connected directly to the ADC. The orange cable coming from the FPGA (connected to the upper connection of the FPGA frontside should be connected to the PC used to collect the data (in most cases that should be the DAQ).

### ADC
The ADC is powered by the FPGA it is inserted into. It converts the analog input to a digital data version that the FPGA can read and transfer. The possible analog input ranges from -2V to 2V, one should not input voltages significantly higher than that.
The data the ADC transfers to the FPGA is of a format of 14 bit/datapoint. The maximum resolution between two datapoints at the current version (no amplification included) is 4 (digital), which corresponds at the moment to 4*2/(2**16-1)V (again, no amplification included). The transformation factor between 1 (ADC output digital value) and the received voltage is 1 corresponds to 2/(2**16-1)V.
The noise analysis on the ADCs resulted in the fact that ADC 1 (labeled as such) provides much less electronic noise than ADC 2 and is therefore to be used on the DAQ machine.
![ADC view from the right](https://user-images.githubusercontent.com/88897700/129828965-d3f268f7-9076-46c9-881b-816ecfcb9c3b.jpg)
![ADC view from the left](https://user-images.githubusercontent.com/88897700/129829373-e56c2e1e-f3f1-40b6-9661-bb43f5f8d286.jpg)

### Breakout board
The breakout board connects the accelerometers into one cable which can then go to the ADC for the data to be processed. The breakout board itself contains any wanted amplification as well as a low highpass-filter, which filters DC offsets from the inputs. The breakout board has 16 inputs, the first of which (channel 0) is to be used to measure the input voltage of the accelerometers.
![Breakout board](https://user-images.githubusercontent.com/88897700/129829374-4a048227-c372-4889-9e03-ad1f7eeed7d6.jpg)

### Accelerometer connections and accelerometers
The accelerometers (ADXL 1005, datasheet on the github) have six input pins, of which 3 have to be connected. These are VDD and ground on one side of the sensor and Vout on the other. The corresponding cables have connections corresponding exactly to that and need to be put on the accelerometers exactly that way. The VDD/ground part is then connected to the voltage source, the Vout part to the breakout board. The cables are relatively instable (especially the connection in between the two parts) and are therefore to be handled with care. 
The standard minimum noise level on the accelerometer output is 75µg/sqrt(Hz). The accelerometers are to be powered with 5V DC, they can be powered from 3V to 5.25V, but their best response is at 5V. The output is ratiometric to the input (that is why the input is measured as well). The input source is one of the DC sources in the lab, connected at the 'high' labeled port of the source.
![Accelerometer](https://user-images.githubusercontent.com/88897700/129829615-8eeaafb2-e8bd-4e89-a020-63fdf8888f19.jpg)
![Cable](https://user-images.githubusercontent.com/88897700/129829369-288b09f3-f5d3-4300-900d-279e2c5aea33.jpg)