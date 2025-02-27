## System Diagrams

### System Block Diagram
<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Misc/OSGC_system_block_diagram_Hopfensperger.png" width = 1000>
  <br>
  Simplified OSGC system setup block diagram with important internal signals. (NOTE: Power signals not included in block diagram.)
</p>
<br>

### System Schematic
<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Misc/OSGC_setup_schematic_Hopfensperger.png" width = 1000>
  <br>
  OSGC system setup schematic. (NOTE: Amp block used for simplified viewing versus breaking it down into its components.)
</p>
<br>

There are two main differences between this OSGC system and the [original system](https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/wiki/Z.-Original-System-Setup):
1. The OSGC system amplifier board has been broken down into its components and directly integrated into the PCB,
2. The OSGC system is missing the 1 kOhm load resistor after the amplifier due to oversight.

<br>

### Labeled PCB Image
<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Misc/OSGC_PCB_breakdown_labeled_Hopfensperger.jpg" width = 500>
  <br>
  Labeled Raspberry Pi hat PCB.  
</p>
<br>


---
## High-Pass Filter
**Purpose:** Remove the DC offset from the capacitor ripple voltage signal.

The capacitor ripple voltage signal coming from the Buck converter has a 11.5 V DC offset (when the Buck converter input voltage is 24 V) and oscillates by 100 mV at 50 kHz. To be able to amplify the signal later, the DC offset needs to be removed.

The high-pass filter has a 20 nF capacitor and a 10 kΩ resistor, causing the filter to have roughly an 800 Hz cutoff frequency. The 800 Hz cutoff frequency means that any frequencies below 800 Hz will be blocked (including DC - 0 Hz), and any frequencies above 800 Hz will be let through.

<br>

---
## Amplifier
**Purpose:** Amplify the filtered capacitor ripple voltage signal.

Since the capacitor ripple voltage only oscillates by 100 mV, the signal needs to be amplified for easier sampling later.

The amplifier adds a small DC offset to the signal, and it amplifies to signal so that it oscillates between 0 V and 2 V. The amplifier would not work if the signal went below 0 V, so that is why it adds a small DC offset back to the signal.

The amplifier on the PCB is a broken-down version of the [AD620 Instrumentation Amplifier Module](https://protosupplies.com/product/ad620-instrumentation-amplifier-module/) ([more info](https://www.electroschematics.com/module/)). It includes the following three integrated circuit (IC) chips:
- [AD620](https://www.lcsc.com/datasheet/lcsc_datasheet_2304140030_Analog-Devices-AD620ARZ-REEL7_C9675.pdf)
- [TL7660](https://www.lcsc.com/datasheet/lcsc_datasheet_1810181612_Texas-Instruments-TL7660CDR_C130206.pdf)
- [LM358](https://www.lcsc.com/datasheet/lcsc_datasheet_1810181640_Texas-Instruments-LM358DR_C5423.pdf)

<br>

### AD620 - Low Cost Low Power Instrumentation Amplifier
The AD620 is responsible for gain amplification of the input signal. It is advertised as being able to provide a gain of 1 to 10,000 with the help of 1 external resistor (or potentiometer, in our case). This IC can also be powered with +/- 2.3 V to +/- 18 V, so I chose to power it with +5 V provided by the Raspberry Pi.

#### 100 kΩ Potentiometer

<br>

### TL7660 - CMOS Voltage Converter

<br>

### LM358 -  Dual Operational Amplifiers

<br>

// look into amp gain value?
// explain what each pot does

<br>

---
## Blue Pill
Purpose: Sample capacitor ripple voltage with ADC and send to Raspberry Pi via UART communication.

// talk about potential for increased sample rate?

<br>

---
## Raspberry Pi
Purpose: Plot sampled capacitor ripple voltage against simulated capacitor ripple voltage.

<br>

