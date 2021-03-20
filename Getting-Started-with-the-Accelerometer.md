ADXL1005 is a low-noise, single-axis* MEMS (Microelectronicmechanical System) with the following main features:

> 1. 42 kHz resonant frequency (working in higher frequencies is not recommended)
> 2. Provides an analog output proportional to mechanical vibration (best between around 100 Hz and 23 kHz)
> 3. Supply operation from 3.0 to 5.25 V. To avoid possible permanent damage do not exceed 5.5 V
> 4. Capacity to measure from -100g to 100g
> 5. A sensitivity of around 20 mV/g (see Figure 1), which means that, in the linear regime, you will measure around 20 mV for every 9.8 m/s^2 the accelerometer feels in its proper rest frame
> 6. A low-pass filter to help prevent noise

*the line labeled "sensitivity" (see Figure 2) shows the axis on which the vibration is measured.

<p align="center">
<figure>
  <img src="https://user-images.githubusercontent.com/42813055/111056810-0f11b180-8450-11eb-9803-870c75916bb5.png" alt="Histogram">
<br>  
<figcaption>Figure 1: Taken from the <a href="https://www.analog.com/media/en/technical-documentation/data-sheets/adxl1005.pdf">Device's datasheet</a><figcaption>
  </div>
</figure>
</p>

<p align="center">
<figure>
  <img src="https://user-images.githubusercontent.com/42813055/111056868-b0990300-8450-11eb-93e6-96a77954c143.png" alt="Accelerometer zoom">
<br>  
<figcaption> Figure 2: ADXL1005 (black) and evaluation board (green), taken from <a href="https://www.analog.com/en/products/adxl1005.html#product-evaluationkit"> Analog Instruments</a><figcaption>
  </div>
</figure>
</p>

To use the device, these are some important considerations:

> 1. Ensure a reliable voltage supply (Done by our DC power supply)
> 2. Overrange detection: Protection system inside the accelerometer that shuts down its clock for 200 to 500 micro seconds when a stimulus greater than twice the full-scale range (= -+ 200g) is applied. Figure 3 shows the behavior of the output when the overrange detector is triggered
> 3. Proper mounting = Ensuring mechanical transfer of the vibration to the device, it is recommended to "_use a
sensor stud mount system while considering the mechanical interface of fixing the ADXL1005 in the stud_".  **HOW?**

<p align="center">
<figure>
  <img src="https://user-images.githubusercontent.com/42813055/111856783-89847a80-8903-11eb-8f77-86af0705002a.png" alt="overrange_plot">
<br>  
<figcaption> Figure 3: Overrange response <a href="https://www.analog.com/media/en/technical-documentation/data-sheets/adxl1005.pdf"> ADXL1005 Datasheet</a><figcaption>
  </div>
</figure>
</p>