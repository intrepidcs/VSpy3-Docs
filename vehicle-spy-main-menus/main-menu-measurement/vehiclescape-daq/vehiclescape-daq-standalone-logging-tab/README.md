# VehicleScape DAQ: Standalone Logging Tab

Standalone Logging in [VehicleScape DAQ](../) generates a script to allow ICS hardware to collect data independently (while disconnected from a computer). This requires that the ICS hardware support an SD card and [CoreMini](../../../main-menu-tools/utilities-coremini-console/) scripting. [This application note](../../../../application-notes/application-note-vehiclescape-standalone-logging/) contains a walkthrough of setting up a standalone logger.

### Creating a Standalone Logger

Follow these general steps to create a standalone logger using VehicleScape DAQ:

1. Verify that the [Database/Hardware Setup](../vehiclescape-daq-database-hardware-setup-tab.md) settings are correct.
2. Select signals to log on the [Channels Tab](../vehiclescape-daq-channels-tab.md).
3. Configure all Standalone Logging settings and click **Generate**.
4. Send the Standalone Logging script to ICS hardware.

After the hardware has finished logging, the data can be retrieved from its SD card using the [Extract/Export](../../../main-menu-tools/utilities-extract-export/) feature. If using a neoVI PLASMA, the data can also be retrieved from just about anywhere using the WirelessNeoVI website.

### Standalone Logging Page Layout

The Standalone Logging page is divided into two main areas (Figure 1):

* **Upper Area:** This is where [Collections and Methods](standalone-logging-collections-and-methods/) are defined. The list on the left shows the collections in this DAQ setup; use the **+** and **-** buttons above it to add or delete a collection. The options on the right belong to the selected collection. Use the **Type** list to choose its method: **Message Capture**, **Bus Query**, **Histogram** or **Memory Dump**. The options in this area change depending on the method. Clear the **Enabled** checkbox to leave a collection out without deleting it.
* **Lower Area:** Four sets of options that apply to all collections in this DAQ setup, regardless of the collection method used. These are described further in Table 1, with links to pages containing more information.

**Table 1: Standalone Logging Universal Option Areas**

| Option Area                                                    | Description                                                                                             |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| [Ethernet 03 / Filter Setup](standalone-logging-collections-and-methods/collections-and-methods-ethernet-daq-method.md) | Options for logging data from the Ethernet DAQ port of the logger. |
| [Status Reporting](standalone-logging-status-reporting.md) | Options for physical logger feedback. |
| [Power Management](standalone-logging-power-management.md)     | Logger power management, sleep and wakeup selections.                                                   |
| [Generation Options](standalone-logging-generation-options.md) | Options for the script. The **Generate** button below them generates the final script and opens a dialog to send it to ICS hardware capable of standalone logging. |

![Figure 1: The VehicleScape DAQ Standalone Logging Tab is logically divided into an upper area that lists collections and shows options that vary depending on the selected collection method, and a lower area with universal options applicable to all methods.](../../../../.gitbook/assets/standalone_logging.gif)
