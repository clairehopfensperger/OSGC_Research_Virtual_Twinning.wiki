## System Assembly

### Connecting Raspberry Pi, Raspberry Pi Hat, and Blue Pill
I was nervous that my Raspberry Pi hat PCB would not fit together with the Raspberry Pi and Blue Pill, so I was eager to fit them together after soldering on the GPIO headers.

Great news, it all fit together!!

<br>

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/PCB_images/rPi_hat_BluePill_connected_fig1_Hopfensperger.jpg" width = 600>
  <br>
  Raspberry Pi, hat, and Blue Pill all connected (view 1).<br>
  <br>
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/PCB_images/rPi_hat_BluePill_connected_fig2_Hopfensperger.jpg" width = 600>
  <br>
  Raspberry Pi, hat, and Blue Pill all connected (view 2).
</p>
<br>

A true beauty.

<br>

### Connecting the Input Signal and Oscilloscope
Before I could test my PCB, I first needed to connect the input signal and (optionally) the oscilloscope probes. The oscilloscope I have been using throughout my research experience is the Rigol DS1054 Z 4-channel oscilloscope, and I used channel 1 (Ch.1) and channel 2 (Ch. 2) when testing my PCB.

<br>

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Misc/OSGC_PCB_oscilloscope_labeled_Hopfensperger.jpg" width = 500>
  <br>
  Labeled image of PCB system with input signal (S+/-) and oscilloscope probes (Ch. 1 and 2) connected.
</p>
<br>

As shown in the image above, I connected the input signal (S+/-) to the terminal block, and the oscilloscope leads to some test points. I connected oscilloscope Ch. 1 to the test points after the high-pass filter to see the capacitor ripple voltage without the DC offset. I connected oscilloscope Ch. 2 to the test points after the amplifier to see the amplified capacitor ripple voltage that is sampled by the Blue Pill.

<br>

---
## Testing

### Verifying Power Levels
Before I even turned on the power supplies and Buck converter, I wanted to verify that the 5 V and 3.3 V voltage sources coming from the Raspberry Pi were connected correctly throughout the PCB. I used a hand-held multimeter and probed the different points that I knew should be 5 V or 3.3 V, and all of the points I tested were!


<br>

### Verifying High-Pass Filter and Amplifier Functionality
With how I hooked up the oscilloscope probes to the PCB, Ch. 1 should show the signal after the high-pass filter, and Ch. 2 should show the signal after the amplifier.

<br>

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Setup_Images_Results/01_17_25/OSGC_PCB_initial_test_oscilloscope_Hopfensperger.png" width = 700>
  <br>
  Oscilloscope view of initial PCB testing (Jan. 17, 2025). Ch. 1 (yellow) is signal after high-pass filter, Ch. 2 (blue) is signal after amplfier.
</p>
<br>

At first glance, the high-pass filter and amplifier worked! Upon further inspection, the amplified signal is not at the same gain level as expected from the original setup results, and there are weird dips in the peaks of the amplified signal. Nonetheless, this step was successful enough to be confident in moving on to the next step.

<br>



