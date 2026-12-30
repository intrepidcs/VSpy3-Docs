# Data Cache Disk Streaming

Data Cache Disk Streaming provides a fast way to save large amounts of unfiltered data in a binary format (.vsb) message buffer file. To set it up, choose **Data Cache Disk Streaming** from the [Setup](./) main menu, or click the arrow on the **Data** button and choose **Data Cache Setup...** (Figure 1).

![Figure 1: The arrow on the Data button opens a menu with the Data Cache selections.](../../.gitbook/assets/spydatacache.gif)

### Turn Data Cache On or Off

Turn the data cache on or off while Vehicle Spy is offline. Use either of these:

* Select **Enable Data Cache Disk Streaming** in the setup dialog.
* Click the arrow on the **Data** button and choose **Data Cache On**.

While it is on, Vehicle Spy streams all network traffic to disk whenever it is running. Each time you start Vehicle Spy, it creates a new .vsb file in the DataCache folder. The file name has the date and time. To open the folder, click the arrow on the **Data** button and choose **Data Cache Directory....**.

### Data Cache Options

The setup dialog has these options:

* **Enable Data Cache During Simulation:** Also saves the traffic when Vehicle Spy runs in [simulation mode](../../basic-operation-of-vehicle-spy/running-and-stopping.md). The names of these files end with SIM.
* **Encrypt Logged Data:** Encrypts the files with the **Password** that you enter. Encrypted files have the .vseb extension.
* **Size (Mbytes):** The most disk space that the data cache files can use. When you start Vehicle Spy and the files use more than this, it deletes the oldest ones. Move any file that you want to keep to a different folder.
* **Browse Data Cache Folder...:** Opens the folder with the data cache files.

If more advanced buffer capture features are needed then [Capture type function blocks](../main-menu-scripting-and-automation/function-blocks/function-blocks-types/capture-type-function-block/) can be used instead.
