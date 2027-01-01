# Options: Spy Networks Tab

Vehicle Spy interacts with a vehicle network through [Vehicle Network Hardware](../../../../vehicle-network-interface-hardware/) available from ICS. The ability to set up various hardware settings can be found using the "Spy Networks" tab in the Vehicle Spy Setup dialog (Figure 1), found under the [Tools](../../) -> [Options](../) menu.

![Figure 1: The Spy Networks tab lets you run in simulation mode or configure your hardware.](../../../../.gitbook/assets/spyHardwareSetup.gif)

Click **OK** to save your changes. Click **Cancel** to close the dialog without saving them.

### Simulation Mode (Figure 1:![](../../../../.gitbook/assets/1.png))

Vehicle Spy allows simulation of hardware by reading a data file and playing it back into Vehicle Spy as if it was coming directly from the hardware. This is useful for training or setting up VS3 files when it would not be possible to utilize the specific hardware or a network.\
\
To enable hardware simulation, first enable the "Simulation Mode" checkbox and select a data file using the "Browse" button. Now going online with the main Vehicle Spy blue play/stop button will immediately begin simulating the data that was selected. If the simulation files are needed to be changed quickly, use the [Run Simulation](../../../../basic-operation-of-vehicle-spy/running-and-stopping.md) selection in the pull down list next to the blue play/stop button.\
\
[Sample data files](../../../../application-notes/sample-replay-files.md) are included in the Vehicle Spy 3 directory. The file "All Bus Traffic.csv" is used in the Vehicle Spy [tutorials](../../../../vehicle-spy-tutorials/) to simulate traffic.

### Hardware Setup (Figure 1:![](../../../../.gitbook/assets/2.png))

If vehicle network hardware is available then use this area to help configure it. If Auto-Detect is not enabled, the hardware connection needs to be specified.

* **Auto-Detect Hardware** - automatically uses the first supported connected device on the system.
* **Selected Devices** - uses the devices you set up in **Select Devices**, by serial number or in ascending serial number order. Use this option to work with more than one device.
* **Enable RTC Sync** - sets the Real Time Clock inside supported hardware to match the PC time. This option and **Sync Multiple Devices to PC** cannot be used together. Turning one on turns the other off.
* **Sync Multiple Devices to PC** - syncs time from the computer.
* **Enable Auto Update** - ensures the current firmware in Vehicle Spy is also in the hardware.
* **Enable Bit Rate Sync** - checks for baud rate conflicts between hardware and [Network](../../../main-menu-spy-networks/networks/setup-a-network.md) settings.
* **Enable Low Latency** - option to try and read USB data quicker. This option should be disabled in most cases.
* **Discover devices on Ethernet** - finds devices that are connected to the PC by Ethernet.

### J1850 VPW Mode (Figure 1:![](../../../../.gitbook/assets/3.png))

This option determines how [J1850 VPW header bytes](spy-networks-tab-j1850-vpw-mode.md) will be treated.

### C Code Interface (Figure 1:![](../../../../.gitbook/assets/4.png))

* **Output Log Size** - Sets how many lines the C Code Interface output log keeps, from 100 to 10000. The default is 100.

### Problem Log (Figure 1:![](../../../../.gitbook/assets/5.png))

* **Show Warnings for Missing A2L Items** - when enabled, suppressed warnings will be displayed in the [Problem Log](../../tools-problem-log.md). If this is disabled minor warnings will not be displayed. Disabled by default.

### OEM Specific Features (Figure 1:![](../../../../.gitbook/assets/6.png))

This area enables helpful features specific to Original Equipment Manufacturers and their suppliers. These settings can directly affect how other areas in Vehicle Spy will appear and operate.

* **General Motors** - GMLAN protocol for General Motors.
* **Enable KWP2000** - Keyword 2000 protocol for Chrysler.
* **Enable J1939** - SAE J1939 protocol, used in trucks and off-highway vehicles.
* **Enable GGDS** - ISO 14229 protocol for Ford.
* **Enable HDLAN** - ISO 14229 protocol for Harley Davidson.

Some of these options also add a category to the Messages view [Filter Bar](../../../main-menu-spy-networks/messages-view/messages-view-filter-bar/). **General Motors** adds GMLAN, **Enable KWP2000** adds Chrysler, and **Enable GGDS** adds Ford. If KWP2000 and GGDS are both on, only the Chrysler category is shown.

### Replay Options (Figure 1:![](../../../../.gitbook/assets/7.png))

* **SW High Voltage ArbId: VSB/CSV Files Only** - When you replay a VSB or CSV file, messages with this ArbId on the SW CAN (single wire CAN) network are treated as high-voltage wakeup messages. Enter the ArbId in hexadecimal. The default is 100. Disabled by default.

### CoreMini (Figure 1:![](../../../../.gitbook/assets/8.png))

* **Enable** [**Hardware Acceleration**](../../tools-utilities/utilities-hardware-acceleration.md) - to use [CoreMini](../../utilities-coremini-console/) to periodically transmit messages as efficiently as possible.

### Messages (Figure 1:![](../../../../.gitbook/assets/9.png))

* **Auto Add J1939 Rx Messages** - Automatically adds J1939 messages to the receive table. **Enable J1939** must also be on.
* **Timestamp Nanosecond Precision** - Shows message times with nanosecond precision.
* **Show Header Signals** - Shows signals that are in the message header, for protocols that have them. Enabled by default.
* **Auto Decode Protocol** - When enabled, will decode diagnostic messages in the messages view.

### VehicleScape (Figure 1:![](../../../../.gitbook/assets/10.png))

* **Enable Traceability** - Enables hidden fields in VSSAL > Generation Options for Author + Project + Vehicle. This feature is intended to help determine who made changes to logging setups.

### Automotive Ethernet Features (Figure 1:![](../../../../.gitbook/assets/11.png))

* **Use PC Ethernet interface** - Enables the use of the PC Ethernet adapter as a data collection source. Changing this setting requires a restart of Vehicle Spy. When you click **OK**, Vehicle Spy asks whether to restart now (Figure 2). If you click **No**, the change takes effect the next time Vehicle Spy starts.

![Figure 2: Vehicle Spy asks to restart after some settings are changed.](../../../../.gitbook/assets/options-restart.png)

### FlexRay PDU Settings (Figure 1:![](../../../../.gitbook/assets/12.png))

* **Update PDUs based on Update Bit** - Some OEMs utilize an update bit to indicate when a PDU is updated. If this option is enabled, PDUs will be updated based on the status of this update bit. Disabled by default.

### Signal Name (Figure 1:![](../../../../.gitbook/assets/13.png))

* **Display Short Name** - Switch from displaying the signal's "long name" to the signal's "short name" as defined in a database file.

### Signal Log CSV Export (Figure 1:![](../../../../.gitbook/assets/14.png))

* **Enable DC Plot Compatibility** - Makes VSpy CSV export compatible with Chrysler "DC Plot".

### Advanced Daq (Figure 1:![](../../../../.gitbook/assets/15.png))

* **Enforce even number of signals in ODT list** - Enabling this option will warn the user if the number of signals selected isn't an even number. This option was to handle an OEM/supplier ECU data acquisition quirk and is likely not necessary. Disabled by default.
* **XCP/CCP Connection Helper** - Displays a new tab in the MEP options called "Connection Helper" that allows fine-tuning of XCP and CCP connect and disconnect options to work around various OEM/supplier ECU quirks.

### Copy to Clipboard Button (Figure 1:![](../../../../.gitbook/assets/16.png))

This button will take a screenshot (as an image) of the currently displayed options panel. This is useful if you want to share your options with another user or if you are asked to send your options to support. After you click "Copy to Clipboard", you can paste the image into an email or online chat.
