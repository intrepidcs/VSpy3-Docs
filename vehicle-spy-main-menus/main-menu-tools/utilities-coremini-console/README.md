# Utilities: CoreMini Console

The CoreMini Console is a tool for loading CoreMini scripts into supported hardware. A CoreMini script runs in the hardware without a PC. Some applications for CoreMini scripts are ECU simulation, data logging, hardware acceleration, and gateways.

CoreMini scripts start as Vehicle Spy 3 setup files. The CoreMini Console converts the setup that is open and loads it into the hardware. To open it, select Tools -> CoreMini Console (Figure 1). If Vehicle Spy is online, it asks whether to stop first.

![Figure 1: The CoreMini Console is in the Tools menu.](../../../.gitbook/assets/CoreMiniConsoleMenu.gif)

The CoreMini Console (Figure 2) compiles the setup when it opens. It compiles again when you change a setting or select a different device. You can also click **Compile**.

![Figure 2: The CoreMini Console.](../../../.gitbook/assets/CoreMiniConsole.gif)

### Check the Build Results

The **Build** tab (Figure 2: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)) shows the results. A red dot is an error, a yellow dot is a warning, and a green dot is information. A check mark means that the script compiled. You cannot send a script that has errors.

The other tabs have settings for the script:

* [SD Card Partition](utilities-coremini-partitions.md)
* [Advanced Settings, User Files, and Security Settings](utilities-coremini-advanced-settings.md)

### Send the Script to a Device

1. Select the hardware in **Target Device** (Figure 2: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)). Click **Hardware Setup** to change the settings of the hardware.
2. In **Storage**, select where in the hardware to store the script. The list shows the storage types that the device has. If the script cannot use the selected storage, **Send** is not available. For example, a script that logs data may need the SD card or EMMC.
3. Turn on **Run After Download** (Figure 2: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)) to run the script as soon as it is loaded. If this is off, the script runs the next time the hardware is powered up without a USB connection. See [CoreMini Control](utilities-coremini-control.md). This option is always on while **Retain Old Data** is on in the [Advanced Settings](utilities-coremini-advanced-settings.md) tab.
4. Click **Send** (Figure 2: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFour.gif)). This replaces the script that is in the hardware.

To remove a script from the selected storage, click **Clear** (Figure 2: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFive.gif)). If the hardware is locked, **Unlock** is shown instead of **Send** and **Clear**. Click it and enter the password.

The bottom of the window shows the connection to the hardware and the result of the last action.

### Advanced Download Settings

Turn on **Show Advanced Settings** (Figure 2: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smSix.gif)) to see a few extra options:

* **Enable RTC Sync** updates the real-time clock in the device when the CoreMini is downloaded. It is on by default.
* **Skip FW Version Check** skips the firmware version check when downloading. It is off by default.
* **Keep & Show** helps you check a setup that uses the [XCP STIM](../../main-menu-scripting-and-automation/function-blocks/function-blocks-types/script-type-function-block-commands/script-type-function-block-command-xcp-stim.md) command. To build a CoreMini, Vehicle Spy generates function blocks that set up the ECU and send its STIM. Check this box, then click **Compile** while Vehicle Spy is offline. If the compile succeeds, those function blocks stay in the setup, set to run on the PC. The CoreMini Console closes, and the Function Blocks view opens to show them. Reload the setup to remove them, and do not save it. Do not send the CoreMini to a device while the setup runs these function blocks on the PC. The box is off by default, and turns itself off once the function blocks are kept.

### Send a Script over CAN

Some hardware devices, such as neoECU, load CoreMini scripts over CAN. Use the **neoECU (CAN)** tab (Figure 3: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smSeven.gif)) for these devices.

1. Select the tool that is connected to the CAN network.
2. Select the network (Figure 3: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smEight.gif)).
3. Click **Poll for neoECUs**, and then select the device in the list.
4. Click **Send**. The script always runs after it is loaded.

![Figure 3: The neoECU (CAN) tab.](../../../.gitbook/assets/CoreMiniConsole2.gif)

### Firmware

The firmware in the device must match this version of Vehicle Spy. If it does not, the download fails and a message is shown at the bottom of the window (Figure 4), unless **Skip FW Version Check** is on.

To update the firmware, click **Hardware Setup** and update the device in the window that opens. For a neoECU, use **Flash Firmware** on the **neoECU (CAN)** tab. Vehicle Spy can also update it automatically when it goes online, if **Enable Auto Update** is on in [Tools -> Options](../tools-options/options-spy-networks-tab/). It is recommended to leave **Enable Auto Update** on.

![Figure 4: Old firmware warning.](../../../.gitbook/assets/CoreMiniLoadOldFirmware.gif)
