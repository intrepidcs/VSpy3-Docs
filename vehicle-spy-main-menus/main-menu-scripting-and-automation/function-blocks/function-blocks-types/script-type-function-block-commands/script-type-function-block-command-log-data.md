# Script Type Function Block Command: Log Data

### Command Description

This command allows data to be logged to a file or device from within a function block script.

### Value Field Parameters

Double-click in the **Value** field to launch the dialog box where data logging settings can be entered (Figure 1).

![Figure 1: Parameter setup for the Log Data command.](../../../../../.gitbook/assets/fb_log_data.gif)

### Insert date/time at start of line

When checked, each entry starts with the date and time, followed by a comma.

### Text to log

The text to be logged. Type it in the box, or press the ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/Functionbutton.gif) button to create it with the [Expression Builder](../../../../../shared-features-in-vehicle-spy/shared-features-expression-builder.md). It can be static text, the value of a signal, or a combination of both.

### Log type

The type of log to create:

* **Raw Text File:** A plain text file. Enter the file extension in the **Extension** box. The default is **txt**.
* **HTML File (\*.htm):** A file encoded using standard HTML.
* **neoECU RS232 Port**
* **neoECU LCD:** Select the start position in the **Start pos** box.
* **neoECU Network:** Select the network in the **Network** box.
* **Host PC:** The **Create wireless neoVI alert** check box is available for this type.

The last four types do not create a file. They are for scripts that run in a [CoreMini](../../../../main-menu-tools/utilities-coremini-console/), and they do nothing when the script runs in Vehicle Spy.

### Use file name / Dynamic file name

These settings are for the two file types. Choose one of these radio buttons to determine where the file's name comes from:

* **Use file name:** Enter a static filename, without an extension, in the adjacent box, or press **...** to select a file. If you do not enter a path, the file is created in the current user's [data directory](../../../../../basic-operation-of-vehicle-spy/data-directory.md).
* **Dynamic file name:** Select an [application signal](../../../application-signals/) in the setup that contains the name of the file. This allows you to change the name of the file on the fly by using [Set Value](script-type-function-block-command-set-value.md) or other commands to adjust the name stored in that application signal. Dynamic file names are not supported in a CoreMini.

### Overwrite file if it exists

This setting controls what happens to an existing file when the script runs in Vehicle Spy. When checked, the command replaces the file each time it runs, so the file contains only the last entry. When not checked, the command adds each entry to the end of the file.

### Make logged data persistent

This setting is for scripts that run in a CoreMini. When checked, the logged data is kept in persistent storage on the device's SD card. **Num Records Persistent Logging** on the CoreMini [Advanced Settings](../../../../main-menu-tools/utilities-coremini-console/utilities-coremini-advanced-settings.md) tab sets how many records are kept.

### Example

The script in Figure 2 adds a line with the engine speed to **LogFile.txt** each time a message arrives. The text to log combines static text and the value of a signal.

![Figure 2: Example script that logs a signal value for each message.](../../../../../.gitbook/assets/fb_log_data_example.png)
