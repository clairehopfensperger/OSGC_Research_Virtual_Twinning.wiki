## Step 1: Set up STM32 Bluepill

### Step 1.1: Download STM32 Cube IDE
- Download the latest version of the IDE [here](https://www.st.com/en/development-tools/stm32cubeide.html#get-software).
  - **Possible issue:** You click download, accept, and then the download doesn’t actually start.
    - **Solution:** Turn off all ad/pop-up blockers.
- Open the IDE application.
- Log in using the `myST` button in the top taskbar.
  - **NOTE:** You'll have to create a free STM32 account to connect to when you make your projects.

### Step 1.2: Open STM32 project
- If using a pre-existing STM32 Cube IDE project, download it.
  - Helpful link for downloading GitHub repos as zipped folders [here](https://download-directory.github.io/).
  - **TIP:** If it's your first time using this IDE and the Bluepill, try out [this tutorial](https://www.youtube.com/watch?v=MMGTHPxAS5s).
- To import an existing project, go to `File > Import > General > Existing Projects into Workspace` and then select the desired project.

### Step 1.3: Build STM32 project
- Press hammer button or select "Build Project" somewhere //UPDATE

### Step 1.4: Connect Bluepill to laptop running STM32 IDE
- Adjust BOOT pins so that BOOT0 is 1 and BOOT1 is 0.
  - **NOTE:** BOOT pins must be in this configuration in order to program the Bluepill ([source](https://www.electronicshub.org/getting-started-with-stm32f103c8t6-blue-pill/)).
- Plug the USB end of the ST-Link into your laptop.
- Connect the St-Link Pins to the Bluepill pins as guided in the following table:

| Bluepill Pin | ST-Link Pin |
| ------------ | ----------- |
| SWCLK        | 2           |
| SWDIO        | 4           |
| GND          | 6           |
| 3.3V         | 8           |

### Step 1.5: Run STM32 project
- Adjust BOOT pins so that BOOT0 is 0 and BOOT1 is 0.
- Press green arrow button or select "Run" // UPDATE
