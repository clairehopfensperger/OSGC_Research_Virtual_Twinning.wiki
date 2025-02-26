## Learning how to use Altium Designer
Having never used Altium Designer, let alone designed a PCB, before, I spend about a week and a half going through [Altium Education courses](https://education.altium.com/courses/) to familiarize myself with the software, design process, and general rules of thumb for PCB design. I completed Units 1, 2, 3, and most of 4, and I found that these units were very helpful with designing my own PCB.

<br>

---
## Designing my PCB Schematic
The main goal of my PCB was to condense the [original system setup](https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/wiki/C.-Original-System-Setup) of `high-pass filter > amplifier board > Blue Pill` down to one board. Due to time constraints, I planned to integrate the high-pass filter and amplifier straight into the PCB, and then I planned to include header pins that would allow the Blue Pill to plug straight into the PCB and connect to the amplifier and Raspberry Pi through the PCB.

<br>

### Bill of Materials
In order to know what components I needed to include in my schematic, I first needed to make a [bill of materials of the original system setup](https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Project%20Parts/BOM/BOM%20-%20Previous%20Setup.xlsx).

As I created and revised my PCB schematic, I updated a [new BOM](https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Project%20Parts/BOM/My%20BOM.xlsx) that tracked all of the components I added to my design, how many of each component I needed, a link to the component on [JLCPCB.com](https://jlcpcb.com/), and several other stats. It was important to me that all of the components I wanted to use were available on [JLCPCB.com](https://jlcpcb.com/) because I wanted to use JLCPCB's PCB fabrication and assembly feature, but in order to do so, I had to use their components.

Updating my [new BOM](https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Project%20Parts/BOM/My%20BOM.xlsx) was a constant battle of finding available JLCPCB components that fit my schematic requirements, were available for purchase, and had footprints available for use in Altium. If a component did not have a footprint already available in Altium, I either had to make it myself (which I stuck to only doing surface mount resistors and capacitors based on size parameters laid out in spec sheets), or I had to find a footprint on a 3rd party website (I used [Ultra Librarian](https://www.ultralibrarian.com/?utm_source=google&utm_medium=cpc&utm_campaign=SEM_Branded&gad=1) or [Snap Magic Search](https://www.snapeda.com/)).

<br>

### Raspberry Pi Hat Template
The internet is an amazing place. I found this [GitHub repo](https://github.com/NilsMinor/Raspberry-Pi-3-Altium-Template) of a Raspberry Pi 3 GPIO hat board template for Altium. Using this template in my project allowed me to focus on schematic design and layout instead of worrying about if I could design a PCB that would fit on a Raspberry Pi. Truly amazing.

The Raspberry Pi GPIO board files included a schematic document and PCB document, and I was able to integrate these into my project. I could connect my schematic to the Raspberry Pi GPIO schematic and then build my PCB on top of the GPIO board.

<br>

### Blue Pill
Before I realized I had a time crunch and wouldn't be able to integrate the Blue Pill into my PCB, I found this [youtube tutorial](https://www.youtube.com/watch?v=6_43WsJML8A) on how to design a Blue Pill in Altium with provided [project files](https://drive.google.com/drive/folders/1h2A7z9TJHi94DTVskRtiVFdMy21IkLaa) and instructions (per the video). Had I have an extra week or two for my PCB development, I would have really liked to use this resource to integrate the Blue Pill straight into my PCB, but instead I just included header pins so that I could plug the Blue Pill into my PCB.

<br>

### Breaking down the Amplifier Board
The amplifier board used in the [original setup]((https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/wiki/C.-Original-System-Setup)) is the **AD620 IA Module**. Each website linked below has a slightly different schematic of the board, so I referenced both schematics while creating my schematic.

Website 1: [Proto Supplies](https://protosupplies.com/product/ad620-instrumentation-amplifier-module/) <br>
Website 2: [Electro Schematics](https://www.electroschematics.com/module/)

<br>

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Research/Amplifier/AD620-Instrumentation-Amplifier-Module-Schematic.jpg" width = 700>
  <br>
  AD620 IA Module schematic from Website 1.<br>
  <br>
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Research/Amplifier/Screenshot%202024-10-29%20at%2010-47-40%20AD620%20IA%20Module.png" width = 700>
  <br>
  AD620 IA Module schematic from Website 2.
</p>
<br>

In the end, my schematic turned out pretty similar to the two shown above, aside from having the high-pass filter before the amplifier. One thing I was careful about when making my schematic is ensuring the presence of decoupling capacitors.

<br>

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Altium/health_monitoring_rPi_hat_schematic_Hopfensperger.png" width = 900>
  <br>
  My schematic of the lowpass filter and amplifier.
</p>
<br>

### Connecting the Schematics
Once I had the high-pass filter/amplifier schematic figured out, I could connect it to the Raspberry Pi and Blue Pill GPIO pins. I created another schematic for the two Blue Pill 1x20 header pins, and I inserted the Raspberry Pi GPIO board schematic. Then, I connected the three schematic pages together with signal names.

<br>

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Altium/STM32_BluePill_connectors_schematic_Hopfensperger.png" width = 900>
  <br>
  Blue Pill GPIO header pins schematic with signal connections.<br>
  <br>
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Altium/rPi_GPIO_schematic_Hopfensperger.png" width = 900>
  <br>
  Raspberry Pi 3 GPIO board schematic with signal connections.
</p>
<br>

---
## PCB Layout

Once my schematics were done, I could upload the circuit design to the PCB board and start laying out the components.

Here are some factors that guided my layout decisions:
- The 2 potentiometers needed to be accessible from the edge of the board because the screws were on the side of the pots instead of the top.
- The 4 pins used for programming the Blue Pill needed to be easily accessible, ideally from an edge.
- The 5 test points should be easily accessible for attaching probes, ideally from edges or close to them.
- The terminal block for the input signal should be on an edge for easy access.

<br>

### Layer Stackup
1. Top signal layer
2. GND layer
3. PWR (5 V) layer
4. Bottom signal layer

<br>

### PCB Layout Images

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Altium/health_monitoring_rPi_hat_PCB_layout_components_Hopfensperger.png" width = 500>
  <br>
  Health monitoring Raspberry Pi hat PCB layout of components.<br>
  <br>
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Altium/health_monitoring_rPi_hat_PCB_layout_top_Hopfensperger.png" width = 500>
  <br>
  Health monitoring Raspberry Pi hat PCB layout of components and top layer signals (red).<br>
  <br>
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Altium/health_monitoring_rPi_hat_PCB_layout_GNDplane_Hopfensperger.png" width = 500>
  <br>
  Health monitoring Raspberry Pi hat PCB GND layer.<br>
  <br>
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Altium/health_monitoring_rPi_hat_PCB_layout_5Vplane_Hopfensperger.png" width = 500>
  <br>
  Health monitoring Raspberry Pi hat PCB PWR (5 V) layer.<br>
  <br>
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Altium/health_monitoring_rPi_hat_PCB_layout_bottom_Hopfensperger.png" width = 500>
  <br>
  Health monitoring Raspberry Pi hat PCB bottom layer signals (dark blue).<br>
  <br>
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Altium/health_monitoring_rPi_hat_PCB_3D_top_hopfensperger.png" width = 500>
  <br>
  Health monitoring Raspberry Pi hat PCB 3D top.<br>
  <br>
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Altium/health_monitoring_rPi_hat_PCB_3D_bottom_Hopfensperger.png" width = 500>
  <br>
  Health monitoring Raspberry Pi hat PCB 3D bottom.
</p>
<br>

---
## Fabricating my PCB

### JLCPCB
I used [JLCPCB.com](https://jlcpcb.com/) for PCB fabrication and assembly. I first bought the components I wanted them to assemble on the board, and then I ordered the PCB for fabrication and assembly. In order to do so, I had to provide the Altium project Gerber files and spreadsheets of [bill of materials](https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Project%20Parts/BOM/Health%20Monitoring%20rPi%20Hat%20BOM.xlsx) and [component layout](https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Project%20Parts/BOM/Health%20Monitoring%20rPi%20Hat%20Layout.xlsx).

I followed [this website](https://jlcpcb.com/help/article/How-to-export-Altium-PCB-to-gerber-files) to create the Gerber files. The following table shows the required Gerber files and what they are:

| Filename | Structure Layout       |
|----------|------------------------|
| x.GTL    | Top Copper Layer       |
| x.GBL	   | Bottom Copper Layer    |
| x.G#	   | Inner Copper Layer     |
| x.GM#    | Board Mechanical Layer |
| x.GKO	   | Keep Out Layer         |
| x.GTO	   | Top Silkscreen         |
| x.GBO	   | Bottom Silkscreen      |
| x.GTS    | Top Soldermask         |
| x.GBS	   | Bottom Soldermask      |
| x.GTP	   | Top Solderpaste        |
| x.GBP	   | Bottom Solderpaste     |
| x.TXT	   | Drill Layer            |

Additional tips on ordering PCBs for fabrication from JLCPCB [here](https://jlcpcb.com/help/article/Instructions-for-ordering).

The minimum PCB order number is 5, and the minimum assembly order is 2 (I think), so I received 5 total PCBs with 2 boards assembled with my ordered parts.

<br>

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/PCB_images/rPi_hat_assembled_top_Hopfensperger.JPG" width = 600>
  <br>
  Top of assembled Raspberry Pi hat PCB.<br>
  <br>
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/PCB_images/rPi_hat_assembled_bottom_Hopfensperger.jpg" width = 600>
  <br>
  Bottom of assembled Raspberry Pi hat PCB.
</p>
<br>

### Soldering on Additional Components
JLCPCB did not have all of the components I needed for my PCB, so I listed those components as "Do Not Populate" (DNP) on my BOM and layout spreadsheets and ordered those components separately from [DigiKey.com](https://www.digikey.com/). 

I soldered on the terminal block for the input signal, the 2 1x20 GPIO headers for the Blue Pill, and the 1 2x20 GPIO header for the Raspberry Pi.

<br>

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/PCB_images/rPi_hat_soldered_top_Hopfensperger.jpg" width = 600>
  <br>
  Top of assembled and soldered Raspberry Pi hat PCB.<br>
  <br>
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/PCB_images/rPi_hat_soldered_bottom_Hopfensperger.jpg" width = 600>
  <br>
  Bottom of assembled and soldered Raspberry Pi hat PCB.
</p>
<br>

I have only ever soldered components onto a PCB one previous time, so this step was a big learning experience for me, and, luckily, everything seemed to go smoothly and all the connections (or at least the important ones) are secure.


