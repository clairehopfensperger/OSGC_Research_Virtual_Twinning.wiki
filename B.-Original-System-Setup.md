## Introduction

The 2023/2024 original system setup and description can be found [here](https://github.com/Epsilon391/High-Frequency-Sampling-for-Circuit-Analysis/wiki).

The following setup and instructions have been slightly altered from the previous year's work to verify that the system works in such a way that it could be converted into a Raspberry Pi hat. The changes I made:
- Removed the need for additional external power supply for amplifier by using the Raspberry Pi 5 V GPIO pins to power the amplifier.
- Removed the need for the UART to USB bus between the Blue Pill and the Raspberry Pi by connecting the Blue Pill UART pins directly to the Raspberry Pi TX/RX GPIO pins and configuring the Raspberry Pi for UART.
- I'm not sure how the Blue Pill was powered before, but now it is powered by the Raspberry Pi 3.3 V GPIO pins.

<br>

---

## System Setup

### System Setup Schematic

Here is a schematic depicting the entire system setup and its connections:

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Misc/original_adjusted_setup_schematic.png" width = 1000>
  <br>
  System setup schematic.
</p>
<br>

### System Setup Images

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Setup_Images_Results/02_25_25/IMG_4105.JPG" width = 700>
  <br>
  System setup top view.<br>
  <br>
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Setup_Images_Results/02_25_25/IMG_4106.JPG" width = 700>
  <br>
  System setup front view.<br>
  <br>
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Setup_Images_Results/02_25_25/IMG_4107.jpg" width = 700>
  <br>
  High-pass filter, amplifier, Blue Pill, Raspberry Pi system up-close view.
</p>
<br>

---

## Step 1: Set up STM32 Blue Pill

**NOTE:** The Blue Pill part number is `STM32F103C8T6`.

### Step 1.1: Download STM32 Cube IDE
- Download the latest version of the IDE [here](https://www.st.com/en/development-tools/stm32cubeide.html#get-software).
  - **Possible issue:** You click download, accept, and then the download doesn’t actually start.
    - **Solution:** Turn off all ad/pop-up blockers.
- Open the IDE application.
- Log in using the `myST` button in the top taskbar.
  - **NOTE:** You'll have to create a free STM32 account to connect to when you make your projects.

<br>

### Step 1.2: Open STM32 project
- Dowload STM32 Cube IDE project [Blue_Pill_Sampling](https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Project%20Parts/STM32_Code/Blue_Pill_Sampling.zip) zip file and unzip project folder.
  - Helpful link for downloading GitHub repos as zipped folders [here](https://download-directory.github.io/).
  - **TIP:** If it's your first time using this IDE and the Blue Pill, try out [this tutorial](https://www.youtube.com/watch?v=MMGTHPxAS5s).
- To import an existing project, go to `File > Import > General > Existing Projects into Workspace` and then select the desired project.

<br>

### Step 1.3: Build STM32 project
- Press hammer button or select `Project > Build Project`.

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Misc/STM32CubeIDE_Build_Hammer.png" width = 500>
  <br>
  "Build" hammer button in the top task bar.
</p>

- Here is the expected console output:
  - **NOTE:** It is fine to have warnings as long as you do not have any errors.

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Misc/STM32CubeIDE_build_output.png" width = 600>
  <br>
  "Build" console output.
</p>
<br>

### Step 1.4: Connect Blue Pill to laptop running STM32 IDE
- Adjust `BOOT` pins so that `BOOT0` is 1 and `BOOT1` is 0.
  - **NOTE:** This `BOOT` pin configuration tells the Blue Pill to use System memory as the boot space, and this setting puts the Blue Pill in "program mode" ([source](https://www.electronicshub.org/getting-started-with-stm32f103c8t6-blue-pill/)).

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Misc/Blue_Pill_BOOT_10.jpg" width = 500>
  <br>
  Image of Blue Pill with BOOT pins in 1-0 position.
</p>

- Connect the ST-Link Pins to the Blue Pill pins as guided in the following table:

| Blue Pill Pin | ST-Link Pin |
| ------------- | ----------- |
| SWCLK         | 2           |
| SWDIO         | 4           |
| GND           | 6           |
| 3.3V          | 8           |

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Misc/ST_Link.jpg" width = 500>
  <br>
  Image of ST-Link with diagram showing pin numbers.
</p>

- Plug the USB end of the ST-Link into your computer.

<br>

### Step 1.5: Upload STM32 project to Blue Pill
- Press green arrow button or select `Run > Run`. 
  - **Possible issue:** You get pop-up about needing ST-Link Server or about ST-Link Server not being up to date.
    - **Solution:** Check STM32CubeIDE for updates (little computer icon will be visible on the right side of the bottom taskbar). If it has potential updates, then update and restart the application.
    - **Solution:** This [youtube video](https://www.youtube.com/watch?v=RDrvFFXttAE) may be helpful.

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Misc/STM32CubeIDE_Run_Arrow.png" width = 500>
  <br>
  "Run" green arrow button in the top task bar.
</p>
<br>

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Misc/ST_Link_Error.png" width = 500>
  <br>
  Example of possible issue pop-up when running an STM32 project.
</p>
<br>

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Misc/STM32CubeIDE_run_output_1of2.png" width = 600> <br>
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Misc/STM32CubeIDE_run_output_2of2.png" width = 600>
  <br>
  "Run" console output.
</p>
<br>

### Step 1.6: Reboot Blue Pill
- Disconnect Blue Pill from ST-Link and computer.
- Adjust `BOOT` pins so that `BOOT0` is 0 and `BOOT1` is 0.
  - **NOTE:** This `BOOT` pin configuration tells the Blue Pill to use Main Flash memory as the boot space, and this setting puts the Blue Pill in "operation mode" ([source](https://www.electronicshub.org/getting-started-with-stm32f103c8t6-blue-pill/)).

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Misc/Blue_Pill_BOOT_00.jpg" width = 500>
  <br>
  Image of Blue Pill with BOOT pins in 0-0 position.
</p>

- If the Blue Pill was not disconnected from power, press the `Reset` button below the `BOOT` pins.
<br>

---

## Step 2: Connect Blue Pill to Amplifier Board

The amplifier and its externally connecting signals are shown below.

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Misc/setup_amp_board.jpg" width = 500>
  <br>
  Image of amplifier board with labeled signal connections. <br>
  (NOTES: The 5 V signal goes into the board Vin pin. S+ and S- go through a highpass filter before going into the board S+/S- pins.)<br>
  <br>
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Research/Blue%20Pill/BluePill_GPIO_Pinout_diagram.png" width = 700>
  <br>
  Blue Pill GPIO pinout diagram.
</p>
<br>

- Using the signal identifiers from the images above, connect the Blue Pill and the amplifier as guided in the following table:

| Amplifier Signal | Blue Pill Pin | 
| ---------------- | ------------- |
| Signal           | PA5           |
| GND              | GND           |


<br>

---

## Step 3: Connect Blue Pill/Amplifier to Raspberry Pi

**NOTE:** This step is different from the original setup step of connecting the Blue Pill to the Raspberry Pi. Before, a UART to USB bus was used, and the Blue Pill was externally powered. Now, the Blue Pill is directly connected to the Raspberry Pi GPIO pins for UART communication and power. Establishing that these direct connections were possible was integral to planning and designing my PCB.

### Step 3.1: Connect Blue Pill to Raspberry Pi
The Blue Pill, amplifier board, and their internally/externally connecting signals are shown below.

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Misc/setup_Blue_Pill_amp_labeled.png" width = 700>
  <br>
  Image of Blue Pill and amplifier board with labeled signal connections.<br> 
  <br>
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Research/Raspberry%20Pi/GPIO-Pinout-Diagram-2.png" width = 700>
  <br>
  Raspberry Pi 3 GPIO pinout diagram.
</p>
<br>

- Using the signal identifiers from the images above, connect the Blue Pill, amplifier, and Raspberry Pi as guided in the following table:

| Blue Pill Pin | Amplifier Pin | Raspberry Pi GPIO Pin |
| ------------- | ------------- | --------------------- |
| +3V3          |               | 1 $~~~~$ (+3.3V)      |
| GND           |               | 6 $~~~~$ (GND)        |
| PA2           |               | 10 $~~$ (UART0 RX)    |
| PA3           |               | 8 $~~~~$ (UART0 TX)   |
|               | Vin (5 V)     | 2 $~~~~$ (+5V)        |

<br>

### Step 3.2: Enable UART on Raspberry Pi
- Plug the power cord in to the Raspberry Pi and allow the Raspberry Pi to boot up.
- Connect a monitor, keyboard, and mouse to the Raspberry Pi.
- Open a terminal and complete the following steps:

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Misc/UART_Raspberry_Pi_steps.png" width = 700>
  <br>
  Instructions of how to enable UART on Raspberry Pi.
</p>
<br>

---

## Step 4: Connect Blue Pill/Amplifier/Raspberry Pi to the Buck Converter

- Connect the amplifier and buck converter signals as guided in the following table:
  - **NOTE:** Make sure you have the load resistor in parallel to the buck converter connecting Vout+ and Vout-. The load resistor goes between the buck converter and the highpass filter/amplifier.

| Amplifier Signal | Buck Converter Signal |
| ---------------- | --------------------- |
| S+               | Vout+                 |
| S-               | Vout-                 |

<br>

---

## Step 5: Connect Raspberry Pi and Buck Converter to power
- If you did not need to complete Step 3.2, plug the USB-micro power cord into the Raspberry Pi and allow the Raspberry Pi to boot up.
- Plug the barrel jack power cord into the buck converter.
- Plug the power supply cord into the DC power supply.
- Connect the DC power supply to the buck converter as guided in the following table:

| DC Power Supply | Buck Converter |
| --------------- | -------------- |
| Channel I +     | V1+ / Vin+     |
| Channel I -     | COM / Vin-     |

<br>

---

## Step 6: Power on Power Supply and Buck Converter
- Turn on the power supply.
- Turn on the buck converter.
- Increase the power supply voltage from 0 V to 24 V.
  - **Possible issue:** The power supply voltage gets stuck below 24 V.
    - **Solution:** Increase the power supply current and then try to increase the voltage again.

<br>

---

## Step 7: Run Python script on Raspberry Pi
- If you did not need to complete Step 3.2, connect a monitor, keyboard, and mouse to the Raspberry Pi.
- Use your preferred method to transfer the following files to a common directory on the Raspberry Pi:
  - [Capacitor_Ripple_Simulated_Voltage_10.9.csv](https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Project%20Parts/Raspberry_Pi/Capacitor_Ripple_Simulated_Voltage_10.9.csv)
  - [ECE_449_RW_to_CSV_adjusted.py](https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Project%20Parts/Raspberry_Pi/ECE_449_RW_to_CSV_adjusted.py)
  - [data.csv](https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Project%20Parts/Raspberry_Pi/data.csv)
- Open a terminal on the Raspberry Pi.
- Navigate to the directory where you transfered in the previous files using `cd`.
- Type `python3 ECE_449_RW_to_CSV_adjusted.py` and press `Enter`.
- When prompted, type 's' and press `Enter` for the script to run.
- General expected outcome:

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/OSGC_Research_Virtual_Twinning/blob/master/2024_25_OSGC_Work/Images/Misc/python_script_general_expected_outcome.png" width = 700>
  <br>
  General expected outcome of python script.
</p>
<br>

- Close the plot to end the script execution.
<br>

- **NOTE:** If the orange line (measured capacitor ripple voltage) is not close in size to the blue line (simulated capacitor ripple voltage), you can adjust the 100k potentiometer (labeled 104) on the amplifier board to adjust the amplitude of the signal. To adjust the DC offset, you can adjust the 10k potentiometer (labeled 103) on the amplifier board. It is helpful to use an oscilloscope to watch the changes happen real-time.
  - **SUB-NOTE:** The measured capacitor ripple voltage signal should not go below 0 V, and the signal should stay between 0 V and 2 V to best fit the simulated ripple voltage.

<br>

---

## Step 8: Powering everything down
- Decrease power supply voltage from 24 V to 0 V.
- Turn off buck converter.
- Turn off DC power supply. 
- Shut down Raspberry Pi (`Top left Raspberry Pi logo button > Shut Down`).
- Unplug power cord from Raspberry Pi.
- Unplug power cords from buck converter and DC power supply.

<br>

