Once you are familiarized with the main features of this device, it's time to check how it behaves under different stimuli.
# Experimental Setup

## Materials
We require:
* One [ADXL1005 with its evaluation board](https://www.analog.com/media/en/technical-documentation/data-sheets/adxl1005.pdf)
* A KeySight [Keysight InfiniiVision DSOX3012A](https://www.transcat.com/media/pdf/Keysight3000AXSeries.pdf) oscilloscope
*A DC Power supply --> Keithley 2220-30-1
* A [BNC adapter](https://www.muellerelectric.com/products/bu-p1270)
* A [BNC to BNC cable](https://www.digikey.com/en/products/detail/amphenol-rf/115101-01-48-00/3125388) cut in 2 halves and arranged like Figure 1 shows
* A [Pulse generator](https://www.berkeleynucleonics.com/sites/default/files/products/resources/505_manual.pdf)
* A [COM-10975 Surface Transducer](http://cdn.sparkfun.com/datasheets/Components/General/GD-003.pdf)
* An L-shaped piece of Plexiglass or other stiff plastic (see Figure 2)
* 4 4/40 screws, 1 drill bit, 1 4/4 thread

<p align="center">
<figure>
  <img src="https://user-images.githubusercontent.com/42813055/111673986-e98afc00-87f1-11eb-9b99-8eb9cd5e85a6.png" alt="BNC_modified">
<br>  
<figcaption>Figure 1: modification to the BNC to BNC cable
  </div>
</figure>
</p>

<p align="center">
<figure>
  <img src="https://user-images.githubusercontent.com/42813055/111674223-2820b680-87f2-11eb-9bba-a7012f2c38ab.png" alt="L_shape">
<br>  
<figcaption>Figure 2: We used plexiglass for the L-shape platform because it is stiff compared to other plastics, so it helps to transfer the vibration to the accelerometer, instead of damping or distorting it. We did not use a metallic platform because it can discharge the accelerometer when the metallic ends due to soldering touch it.
  </div>
</figure>
</p>

## Arranging setup:

First Use the drill press to make four holes in the L-shaped plastic corresponding to the 4 holes of the evaluation board, then, tap the threads on the holes and screw the accelerometer to its new platform, as shown in figure 4.

A few recommendations: the holes should be deeper than the height of the screws, because tapping the threads may push to the bottom some material. Also, if you have plastic screws, do not force them in, but screw them gently, considering they could break more easily.

<p align="center">
<figure>
  <img src="https://user-images.githubusercontent.com/42813055/111880278-dd817480-8980-11eb-8be5-806a6888f769.png" alt="L_adxl">
<br>  
<figcaption>Figure 3: Accelerometer coupled to the plastic platform
  </div>
</figure>
</p>

Set the DC power supply to work in 5V (and set 5.5V to be the maximum output for safety reasons), connect its output to ground (GND) and Vcc on the evaluation board. Then, connect the oscilloscope to the Overrange (Or) and Output Voltage (Vout). Check that the oscilloscope's impedance is set to 1 MOhm. You should now see a continuous voltage output of around 2.5V (half of the input voltage).

Finally, clamp the platform to the table to avoid other vibration contributions like bouncing or friction. We want all the system to vibrate as a whole.

<p align="center">
<figure>
  <img src="https://user-images.githubusercontent.com/42813055/111880803-e9bb0100-8983-11eb-9f05-bcf4c03e3706.png" alt="setup_damp">
<br>  
<figcaption>Figure 4: Complete setup. On the first half of the oscilloscope's measurement, we measure a constant voltage output of around Vin/2. On the second half, the response to a gentle hit to the table is measured. As expected, a damped oscillation is measured, corresponding to the rapid loss of energy after the table is hit.
  </div>
</figure>
</p>

## Sensitivity along other axes
Another test to check the sensor is to measure the response of the system in its correct position (sensitivity axis parallel to the vibrating surface's normal vector) and compare it to the case when the accelerometer is rotated 90 degrees. Results are shown below. This experiment proves that the signals acquired are caused by the physical accelerations measured by the sensor, had the output been similar, it would have meant that the main contribution to the signal was not coming from the vibration of the platform, but from other effects not well characterized like noise, reflection from the oscilloscope back to the cabling, etc.

Correct position             |  Position rotated by 90°
:--------------------------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------------------------:
![image](https://user-images.githubusercontent.com/42813055/111934400-b36ea600-8a97-11eb-8bd4-cc3930ad3ac9.png) |  ![image](https://user-images.githubusercontent.com/42813055/111934436-c8e3d000-8a97-11eb-92e4-25f8d1b0d815.png)

## Single frequency response
A single frequency sound was played at 9274 Hz. Figure 5 shows the measurement of the vibration caused in the sensor (yellow). A powerful tool to find the frequencies involved in the signal is to use the Fast Fourier Transform (FFT) on the oscilloscope. To do this, press the _math_ button, look for the FFT option, adjust the y scale to Vrms, and the x scale to range between DC (or a few Hz) and around 20kHz. The result is shown in color purple, where a single peak centered at around 9.27 kHz is found, agreeing with expectations. **Note** that the FFT allows the opportunity to study the bandwidth of the sensor's response, which could be a useful approach to calculate its precision.

<p align="center">
<figure>
  <img src="https://user-images.githubusercontent.com/42813055/111933701-62aa7d80-8a96-11eb-93c7-864c28347354.png" alt="resonance">
<br>  
<figcaption>Figure 5: Single frequency response near the accelerometer's resonance.
  </div>
</figure>
</p>

##Transfer function
The surface transducer is placed below the accelerometer and connected to the oscilloscope's wave generator. A sine wave is then passed to the transducer, with a fixed amplitude of 5.0 Vpp. With this setup, it is possible to create the transfer function of the accelerometer, which accounts for the output amplitude for a fixed input amplitude as a function of the input frequency. 
For this study, the output amplitude was computed in the Fourier space, as the contribution of the vibration to the accelerometer's output can be better distinguished from the noise. Therefore, each amplitude shown in Figure 6 corresponds to the FFT peak with a frequency equal to the input frequency, which is also the main peak in the spectrum for input frequencies between 230 and 17kHz.

<p align="center">
<figure>
  <img src="https://user-images.githubusercontent.com/42813055/115432545-7e5b8d80-a1d4-11eb-89a5-96f488a02cc0.png" alt="transfer function">
<br>  
<figcaption>Figure 6: Transfer function for the accelerometer using the COM 10975 Surface Transducer.
  </div>
</figure>
</p>

Moreover, the low-pass filter of the accelerometer was unsoldered to study how its behavior would change in larger bandwidths, which is the expected region of interest for future gravitational constraints in Dark Matter by Windchime. We found that these commercial accelerometers respond to frequencies up to around 80 kHz, around 14% higher with respect to the ADXL1005 Datasheet report, although extremely weak for frequencies above 72 kHz. Results are shown in Figure 7 and Figure 8

<p align="center">
<figure>
  <img src="https://user-images.githubusercontent.com/42813055/115432435-5bc97480-a1d4-11eb-8b14-6e6ab0ea0cbc.png" alt="transfer function no pass low freq">
<br>  
<figcaption>Figure 7: Transfer function without low-pass filter for low frequency range
  </div>
</figure>
</p>

<p align="center">
<figure>
  <img src="https://user-images.githubusercontent.com/42813055/115429142-1f484980-a1d1-11eb-9a57-3bbbdb1aff1d.png" alt="transfer function no pass high freq">
<br>  
<figcaption>Figure 8: Transfer function without low-pass filter for high frequency range
  </div>
</figure>
</p>

We identify various peak sources such as the transducer's resonance peak at around 480 Hz (corresponding to the COM10975 Datasheet report at 530 +/- 30%), the accelerometer's resonance peak at around 45 kHz, 7% higher than the value reported by its datasheet, and several secondary peaks that could be related to resonances in the mounting components. 

This study sets a limit on the frequencies to be used in the full set-up of Protochime, suggests a specific bandwidth for maximum sensitivity, and characterizes the behavior and correct calibration of the sensor. Additionally, in terms of hardware, the calibration set-up shown in Figure 9 was created in the process, which allows to rapidly replicate the work with other accelerometers.

<p align="center">
<figure>
  <img src="https://user-images.githubusercontent.com/42813055/115436010-769de800-a1d8-11eb-9275-d770af806053.png" alt="full setup">
<br>  
<figcaption>Figure 9: Calibration set-up to test commercial accelerometers with an oscilloscope, a wave generator, a DC power supply, a transducer and a mounting for the sensor. The oscilloscope displays in yellow the output voltage from the accelerometer, and in purple its FFT. Its main peak coincides with the transducer frequency induced by the wave generator
  </div>
</figure>
</p>