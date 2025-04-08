## PCB Improvements

### Pseudo-Live Sampling
I thought it would be interesting to implement pseudo-live sampling and data plotting to see a closer demonstration of what the sampled capacitor ripple voltage would look like in "real time".

#### Demo:
> Click on the thumbnail below to go to Youtube video!

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/9D7nYiDVuFA/0.jpg)](https://www.youtube.com/watch?v=9D7nYiDVuFA)

<br>

To implement this pseudo-live sampling, I adjusted [ECE_449_RW_to_CSV_adjusted.py](https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Project%20Parts/Raspberry_Pi/ECE_449_RW_to_CSV_adjusted.py) and made it into a new python script, [OSGC_virtual_twin_pseudo_live_sample.py](https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Project%20Parts/Raspberry_Pi/OSGC_virtual_twin_pseudo_live_sample.py). I made two main adjustments:
1) Changing how the graphs are drawn for redrawability, and 
2) Moving the Blue Pill sampling trigger and python csv writing into a for-loop for repeatability.

<br>

#### Adjusting Graph Drawing

<p align = "center">
  <kbd><img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Misc/python_adjusted_plot_ss.png" width = 500></kbd>
  <kbd><img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Misc/python_pseudo_sample_plot_ss.png" width = 500></kbd>
  <br>
  TOP/LEFT: ECE_449_RW_to_CSV_adjusted.py graph drawing; BOTTOM/RIGHT: OSGC_virtual_twin_pseudo_live_sample.py graph drawing.
</p>
<br>

First, I added `plt.ylim(-0.1, 0.1)` to ensure that each drawn graph has consistent y-axis limits for visual continutity.

Second, I added several statements to draw the figures, as explained below in the code snippet:

```py
plt.draw()        # Update the figure with any new plot changes
plt.pause(0.5)    # Pause execution for 0.5 seconds to allow updated plot to be displayed
plt.clf()         # Clear current figure of any existing plots before new changes
```

It was important to use `plt.clf()` so I could keep the figure open but still clear it for the next sampled graph to be displayed so the plots didn't overdraw each other.

<br>

#### Implementing For-Loop

<p align = "center">
  <kbd><img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Misc/python_adjusted_trig_csv_ss.png" width = 500></kbd>
  <kbd><img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Misc/python_pseudo_sample_trig_csv_ss.png" width = 500></kbd>
  <br>
  TOP/LEFT: ECE_449_RW_to_CSV_adjusted.py csv writing; BOTTOM/RIGHT: OSGC_virtual_twin_pseudo_live_sample.py csv writing.
</p>
<br>

First, I created a variable `samps` which is how many times the for loop runs/how many times the capacitor ripple voltage is sampled and plotted.

Second, I put all of the code that is responsible for triggering the Blue Pill to sample the voltage (`ser.write('s'.encode())`), opening a csv file to received the sampled data, and plotting the sampled data in a for loop that iterates `samps` times.

<br>

---
## Research Future work
- Improve pseudo-live sampling to get sampling as close to live as possible for better visualization of the signal in real time.
- Double the Blue Pill sample rate for more detailed data sampling and more accurate visual comparison between simulated and sampled signals.
  - Figure out how to ensure signal ratio is consistent between sampled and simulated signals to see if there is a vertical size difference.
- Create more digital twin models for more extensive health monitor system testing.
