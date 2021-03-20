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

## Noise behavior

## Single frequency response