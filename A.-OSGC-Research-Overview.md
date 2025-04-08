## Background
As technology advances and we push the boundaries of research, it is vital that we find reliable ways to predict when our electronics may fail. With the ever-growing developments in space exploration, such as with the Artemis missions, more dependable safety measures are becoming necessary as we venture into dangerous conditions with ambitious goals. 

Capacitors are one of the largest sources of component failure, specifically in power electronics. By determining when components will fail, we could balance between replacing components too often which can get expensive, and waiting to replace them until they fail which can become dangerous. 

Currently, digital systems have more developed and advanced resources for system simulation and analysis due to the simplified discrete nature of their signals. On the other hand, analog systems such as power electronics have more complex continuous and varying behavior and therefore do not currently have widely available and reliable means of simulation, health monitoring, and failure prediction.

<br>

---

## Research Overview

The purpose of my research project is to design and fabricate a printed circuit board (PCB) that combines and condenses a previously developed multi-part system used to monitor the health and detect the failure point of power electronics to make the system smaller, more affordable, and scalable. The Ohio Space Grant Consortium has sponsored my research, so I am focusing on how this technological advancement could benefit space applications. Power electronics are an integral part of space applications as they are used for power conversion which converts power to different necessary forms, power conditioning which provides a stable and reliable power supply from intermittent energy sources like solar panels, and power management which is used to safely charge and discharge power supplies.

The failure detection system that I am developing my research upon uses virtual twinning, or digital simulation, to compare a simulated model of a capacitor in a power converter to the actual capacitor in the power converter. The system monitors and analyzes different characteristics of the capacitor to determine if the capacitor is near or actively in failure. By condensing this system to one Raspberry Pi HAT ("Hardware Attached on Top") PCB that interacts with a Raspberry Pi, it will be easier to transport because of the decreased size, more affordable due to the reduced amount of equipment required for use, and more scalable as the components included in the design allow for adjustable functionality. All of these factors make this circuit failure detection system a great choice for space applications where capacity may be limited and the testing needs could change unexpectedly and in real time.

Parallel to this research, I am also participating in senior capstone work that focuses on building a reliable virtual twin of an aluminum electrolytic capacitor (AEC) in a low-pass filter. To do so, we are artificially aging a sample of AECs above their rated performance temperature and taking measurements throughout the aging process. Our goal is to create a database of AEC characteristics through their lifecycle for comparison to real AECs to determine their age and if they are near or in failure. We hope that by creating a base model of an electrolytic capacitor in simple circuitry we will be opening the door to more advanced models that can be built upon our model and used for digital twin health monitoring, failure detection, and even failure prediction.

<br>

### Research Process Overview
My research process consisted of 3 main steps:
1. Understand previous system,
2. Develop and fabricate condensed PCB of system, and
3. Test and improve system.

<br>

#### Understand Previous System
To understand the previous system, I spent several weeks learning how to set up the system, program it, and operate it. The entire setup/operation process is outlined in [B. Original System Setup](https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/wiki/B.-Original-System-Setup). I made several minor adjustments to the original system (which are also explained in B. Original System Setup) in preparation for PCB design to verify that the design I had in mind would operate correctly.

<br>

#### Develop and Fabricate Condensed PCB of System
While working to understand the previous system and while designing my Raspberry Pi HAT, it was important to know what each component's purpose was and how all of the components would interact with one another, which I detailed in [C. OSGC System Investigation](https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/wiki/C.-OSGC-System-Investigation).

My entire design and fabrication process for my PCB is laid out in [D. OSGC PCB Design Process](https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/wiki/D.-OSGC-PCB-Design-Process), including information on PCB design via Altium Designer and on PCB fabrication and assembly via JLCPCB. 

<br>

#### Test and Improve System
Once my Raspberry Pi HAT was fully assembled, I tested it to verify correct functionality, and the test process and results are laid out in [E. OSGC System Testing](https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/wiki/E.-OSGC-System-Testing). To test my system, I followed the setup process I developed for the new system, which is outlined in [F. OSGC System Setup](https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/wiki/F.-OSGC-System-Setup).

With the time I had remaining for this research, I worked to improve the new system, and I also contemplated what kind of future work this research could go through, all explained in [G. OSGC System Improvements and Future Work](https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/wiki/G.-OSGC-System-Improvements-and-Research-Future-Work).

<br>

---

## Power Systems Health Monitoring in Space Applications

NASA had developed a similar health monitoring system called the Inductive Monitoring System (IMS) [1]. IMS is a data-driven anomaly detection system. It extracts “models of normal system operation from archived data,” which it gathers during its learning process by taking measurements of the system during normal operation [1]. Then, during IMS’s monitoring process, the system “reads and normalizes real-time or archived data values” and attempts to fit it to the model [1]. If any of the data parameters are outside of the expected values decided by the model, IMS reports that behavior, and as the parameters stray further from the expected values, the system alerts the user to a potential anomaly [1]. This anomaly detection system is similar to my research’s health monitoring system as it compares a model of the system under test to the measured values of the system under test. My research strives to remove the need for the hardware that is used to measure the normally operating system by replacing it with the digital twin version of the system. Since sensors and other hardware can have failure rates of their own, removing the need for them could result in more reliable health monitoring and, eventually, failure prediction.

[1] D. L. Iverson, R. Martin, M, Schwabacher, L. Spirkovska, W. Taylor, R. Mackey, J. P. Castle, and V. Baskaran. “General Purpose Data-Driven System Monitoring for Space Operations.” in Journal of Aerospace Computing, Information, and Communication, Volume 9, No. 2, Oct. 2012. [Online]. Available: https://c3.ndc.nasa.gov/dashlink/static/media/publication/IMS_JACIC.pdf

<br>

---
## Claire's 2025 OSGC Student Research Symposium Presentation
> Click on the thumbnail below to go to Youtube video!

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/kJepFy95Sf4/0.jpg)](https://www.youtube.com/watch?v=kJepFy95Sf4)

