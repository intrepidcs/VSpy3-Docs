# Standalone Logging: Generation Options

The last of the [Standalone Logging](./) sections contains options that control the generation of the logger script, and the **Generate** button, which actually initiates the generation. These are universal settings that apply to all collections.

Figure 1 shows the primary settings for the Generation Options section of Standalone Logging. The options are explained in detail below.

![Figure 1: Standalone Logging Generation Options and Generate Button.](../../../../.gitbook/assets/spyvssalgenerate.gif)

### Generate Decoding Database

You can have Vehicle Spy generate a database for you that will decode the data logged by your setup using the databases you have chosen.

When this feature is enabled, you have a choice of where to put the data:

* **Transfer to SD card:** Save the decoding database to the logger's SD card.
* **Save to local file system:** Save the decoding database on the PC.

### Set Default ASC/BLF Network Mappings

Use this button to choose the channel number that each network gets when the logged data is saved in the ASC or BLF format.

### Encryption Password

Click **Click to set an encryption password** to encrypt the logged data. The button then changes to **Click to clear encryption password**, which removes the password.

### Generate For CoreMini / Vehicle Spy

Normally this drop-down box will be set to **CoreMini** to generate a CoreMini script to download to a logger. Change it to **Vehicle Spy** to generate a script for use within the software, such as for debugging purposes.

### Clean Button

The **Clean** button is next to the **Generate** button. Press it to remove automatically-generated function blocks, application signals and messages with the "\_VSSAL" suffix. This essentially undoes the actions of the **Generate** button.

### Advanced Options

Press the **Advanced Options** button to launch the **Advanced Generator Options** dialog box. This interface has five tabs, which are explained below.

### Advanced Tab

Several general options can be set here (Figure 2):

* **Force use of partitions:** When checked, partitions are always used, not only for pre/post collections.
* **Override number of partitions calculation:** Overrides the calculated number of partitions with a specific value.
* **Use EnterExtendedSession:** When using ISO 14229, use diagnostic job $10/03 to initiate diagnostics with ECUs.
* **MISC I/O for power management batt. pack or data acq. device:** When enabled, allows you to select a MISC I/O output on the ICS logger to control external devices across logger sleep/wake cycles.
* **Use Backup Battery/Super Capacitor:** Use the backup power of the logger, if it has any. This is on by default.
* **Networks to ignore for the "On No Bus Activity" option:** Select which networks, if any, are to be ignored in the expression that is generated to put the logger to sleep.

**Note:** The **Networks to ignore for the "On No Bus Activity" option** settings are the same as those found under **Advanced Options** in the [Power Management](standalone-logging-generation-options.md) area.

![Figure 2: Standalone Logging Advanced Generator Options, Advanced Tab.](../../../../.gitbook/assets/spyvssalgenerate_advanced_1.gif)

### Auto Disable Diagnostics Tab

The options in this tab (Figure 3) allow you to configure diagnostics to be automatically disabled under certain conditions.

The primary option is **Automatically stop diagnostic requests to ECUs when a separate tool makes a request**. This is disabled by default; when enabled, diagnostic requests will be stopped when another tool makes a request. Selecting this option also enables the other settings in this area (Figure 3).

If you have enabled the option above, the **If no diag commands exist from a separate tool restart commands after timeout** option is available. When selected, if an amount of time elapses greater than the figure next to **Timeout in seconds** without diagnostic requests from a separate tool being received, then normal diagnostic commands will resume.

The table at the bottom of the tab allows you to add or delete specific IDs and networks. If a message appears matching any network / arbitration ID pair, the logger will stop transmitting all diagnostic messages.

![Figure 3: Standalone Logging Advanced Generator Options, Auto Disable Diagnostics Tab.](../../../../.gitbook/assets/spyvssalgenerate_advanced_2.gif)

### Sleep User Function Blocks Tab

In this tab (Figure 4) you can select function blocks to stop running when the logger enters sleep mode, and those that should begin running when the device wakes up.

**Note:** These settings are the same as those found under **Advanced Options** in the [Power Management](standalone-logging-generation-options.md) area.

![Figure 4: Standalone Logging Advanced Generator Options, Sleep User Function Blocks Tab.](../../../../.gitbook/assets/spyvssalgenerate_advanced_3.gif)

### Wait Between UDS Requests Tab

In this tab (Figure 5) you can add a wait time between the diagnostic requests sent to an ECU. Select an ISO 14229 ECU in the list on the left. For each polling rate (High, Normal, Low), turn on **Add wait of** and enter the time in milliseconds.

![Figure 5: Standalone Logging Advanced Generator Options, Wait Between UDS Requests Tab.](../../../../.gitbook/assets/spyvssalgenerate_advanced_4.gif)

### WiVI VIN Tracking Tab

In this tab (Figure 6) you can set up the logger to request the VIN of the vehicle.

* **Use Ignition Status:** When selected, the **Ignition Running Expression** determines when to start the VIN requests.
* **Enable WiVI VIN Tracking:** Turns on the VIN requests.
* **VIN Number Acquisition Method:** Select **Transmit Message** to request the VIN with a transmit message and read it from the **VIN Response Signal**, or **Diagnostic Job** to request it over DoIP from the ECU with the **Logical Address**.
* **Max Retries** and **Request Frequency:** Set how many times and how often the VIN is requested.

![Figure 6: Standalone Logging Advanced Generator Options, WiVI VIN Tracking Tab.](../../../../.gitbook/assets/spyvssalgenerate_advanced_5.gif)

### Generate Button

This is the main **Go!** button for the Standalone Logging feature. When pressed, Vehicle Spy will use all of the settings entered into various areas of Standalone Logging, and generate the appropriate [function blocks](../../../main-menu-scripting-and-automation/function-blocks/), [application signals](../../../main-menu-scripting-and-automation/application-signals/) and [messages](../../../main-menu-spy-networks/message-editor/). All generated content will be marked with the suffix "\_VSSAL" (for "**V**ehicle**S**cape DAQ **S**tand**A**lone **L**ogging").

Pressing the **Generate** button also opens the [CoreMini console](../../../main-menu-tools/utilities-coremini-console/), which compiles and saves the generated information.
