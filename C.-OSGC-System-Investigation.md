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
  OSGC system setup schematic. (NOTE: Amp block used for simplified viewing versus breaking it down into its components.)</p>
<br>

There are two main differences between this OSGC system and the [original system](https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/wiki/Z.-Original-System-Setup):
1. The OSGC system amplifier board has been broken down into its components and directly integrated into the PCB,
2. The OSGC system is missing the 1 kOhm load resistor after the amplifier due to oversight.

<br>

---
## High-pass Filter
Purpose: Remove DC offset of capacitor ripple voltage.
<br>

---
## Amplifier
Purpose: Amplify capacitor ripple voltage.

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

