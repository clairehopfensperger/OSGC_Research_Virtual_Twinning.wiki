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

After verifying the voltage source levels, I felt confident turning on the power supplies and Buck converter, sending higher voltage levels into the PCB.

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

At first glance, the high-pass filter and amplifier worked! Upon further inspection, the amplified signal is not at the same gain level as expected from the original setup results, and there are weird dips in the peaks of the amplified signal. Nonetheless, this step was successful enough to be confident in moving on to the next step, verifying the Blue Pill functionality.

<br>

### Verifying Blue Pill Functionality
Since everything was hooked up correctly so far, I had high hopes that the Blue Pill would be correctly connected as well.

On the Raspberry Pi, I navigated to the python script `ECE_449_RW_to_CSV_adjusted.py` and ran it how I usually would for the original system setup.

<br>

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Setup_Images_Results/01_17_25/OSGC_PCB_initial_test_rPi_Hopfensperger.png" width = 700>
  <br>
  Raspberry Pi python script output of initial PCB testing (Jan. 17, 2025). Blue line is simulated, ideal capacitor ripple voltage, and orange line is sampled, experimental ripple voltage.
</p>
<br>

The script ran correctly, sampling the amplified capacitor ripple voltage and plotting it against the simulated, ideal ripple voltage! It was a total win! Though, seeing the sampled voltage in this format really emphasized the incorrect amplifier gain and the weird dip in the peaks of the voltage. Next step, investigate these differences and fix them.

<br>

### Adjusting PCB Settings to Correct Signal Gain
The most likely reason for the incorrect amplifier gain is that the gain potentiometer (100k Ohm pot, labeled '104') must be at the wrong value. When I first tried to spin the screw, it did not seem to make much of a difference in the gain. So, I took the PCB off the Raspberry Pi and checked the potentiometer values with a multimeter. Then, I checked the potentiometer values on the amplifier board from the original setup, and I compared the two sets of values.

<br>

|                           | PCB        | Amp Board   |
|:-------------------------:|------------|-------------|
| **Gain Pot (`104`)**      | 78.4k Ohms | 11.47k Ohms |
| **DC Offset Pot (`103`)** | 9.78k Ohms | 10.42k Ohms |

<br>

The PCB gain pot's value was way higher than the amp board gain pot's, so I turned it down to about the same value and tested the PCB again.

<br>


<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Setup_Images_Results/01_17_25/IMG_3793.JPG" width = 700>
  <br>
  Oscilloscope view of PCB testing after adjusting the gain potentiometer (Jan. 17, 2025). Ch. 1 (yellow) is signal after high-pass filter, Ch. 2 (blue) is signal after amplfier.<br>
  <br>
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Setup_Images_Results/01_17_25/IMG_3794.JPG" width = 700>
  <br>
  Raspberry Pi python script output of PCB testing after adjusting the gain potentiometer (Jan. 17, 2025). Blue line is simulated, ideal capacitor ripple voltage, and orange line is sampled, experimental ripple voltage.
</p>
<br>

Adjusting the potentiometer worked! Now the gain of the measured signal matches more closely to the simulated signal.

<br>

### Investigating the Weird Signal Dip
I conferred with my research advisor, Dr. Mark Scott, and after adjusting the Buck converter voltage source and testing the setup with and without the load resistor, we decided that the dip in the signal is probably a more accurate reading of the noise in the system than the original system was able to measure. We think that the leads I am using between each part of the system are not the best quality, so they are probably introducing noise into the signal. This investigation was a good show of the importance of quality equipment in a test setup.


