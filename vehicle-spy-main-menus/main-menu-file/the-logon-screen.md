# The Logon Screen

After opening Vehicle Spy, the first screen displayed is the Logon screen (Figure 1). If Vehicle Spy has been used on the current PC before, click the drop down and select the desired logon name. If you have not used Vehicle Spy before or you wish to create a new logon name, press the **+** button (Figure 1:<img src="../../.gitbook/assets/1.png" alt="" data-size="line">) and enter the name in the dialog that opens. Entering a logon name creates a [Data Directory](../../basic-operation-of-vehicle-spy/data-directory.md) folder of the same name within the Vehicle Spy Data Directory. This is the default location where all of your personal settings and data files will be stored.

For example, if a user logs in as "Jane Doe", a corresponding "Jane Doe" folder will be located at "C:\IntrepidCS\Vehicle Spy 3\Data Directory\Jane Doe\\". This is the default location. You can change it on the [Directories tab](../main-menu-tools/tools-options/options-data-directories.md) of **Tools > Options**.

To remove a user, the user [Data Directory](../../basic-operation-of-vehicle-spy/data-directory.md) must be deleted.

When a name is selected, Vehicle Spy will use that user's data directory, recent files, and file locations.

The current platform is shown in the **Platform** list on the main toolbar (Figure 1:<img src="../../.gitbook/assets/2.png" alt="" data-size="line">). Each platform name represents an entire group of databases. Platforms and databases can be configured by clicking the <img src="https://cdn.intrepidcs.net/support/VehicleSpy/assets/DatabaseIcon.gif" alt="" data-size="line"> button next to it to open the [Network Databases](../main-menu-setup/network-databases.md) view.

Setup file selections appear in the area below the logon name (Figure 1:<img src="../../.gitbook/assets/3.png" alt="" data-size="line">). This area is divided into four sections, each with its own tab. Quickly switch between the sections by clicking on the desired tab. **Table 1** describes the function of each tab.

To open one of the listed files, simply select it and click the **Open selected file** button (Figure 1:<img src="../../.gitbook/assets/4.png" alt="" data-size="line">). You can also double click a selection and it will open automatically. Right click a file to open its location or copy its path.

The list shows the name, location, and the dates each file was modified and accessed. Click a column heading to sort the list.

If you do not want to select a file from one of your lists when Vehicle Spy opens, you can start with a new setup file by closing the Logon screen with the **X** button (Figure 1:<img src="../../.gitbook/assets/5.png" alt="" data-size="line">) or by selecting **File > New**. To show the Logon screen again, select **File > Logon**.

![Figure 1: The Logon screen lets you customize Vehicle Spy and quickly find setup files](../../.gitbook/assets/spylogon.gif)

**Table 1: Setup file selection tab descriptions**

| Tab       | Description                                                                       |
| --------- | --------------------------------------------------------------------------------- |
| Recent    | Lists the past 100 files you have opened.                                         |
| My Setups | Lists all setup files found in the current user's data directory.                 |
| Examples  | Lists useful example and tutorial setup files included with Vehicle Spy software. |
| Tutorials | Lists tutorial setup files included with Vehicle Spy Software.                    |

When you open a file from the Examples or Tutorials tab, Vehicle Spy saves a copy in your data directory and opens the copy.

### Other Important Features

Useful tutorials are located in the tutorials tab (Figure 1:<img src="../../.gitbook/assets/6.png" alt="" data-size="line">).

The Logon screen also shows what hardware is connected and will let you select a device if more than one unit is connected (Figure 1:<img src="../../.gitbook/assets/7.png" alt="" data-size="line">). Simply right click on the hardware you want to use and click **Select Hardware**. The selected hardware will have a check mark <img src="https://cdn.intrepidcs.net/support/VehicleSpy/assets/chkFilter.gif" alt="" data-size="line"> next to it. To use more than one device, hold CTRL while you select them, right click, and click **Select Hardware**. The <img src="https://cdn.intrepidcs.net/support/VehicleSpy/assets/ConfigureHWIcon.gif" alt="" data-size="line"> **Configure Hardware...** button opens the Device Manager, where you can set the [baud rate](../main-menu-spy-networks/networks/setup-a-network.md) of the device.

If **Use PC Ethernet interface** is selected on the [Spy Networks tab](../main-menu-tools/tools-options/options-spy-networks-tab/) of **Tools > Options**, a second list shows the Ethernet interfaces of the PC. Select the interface to use. Click the refresh button above the list to update it.

When setting up a standalone logger, the **VehicleScape DAQ** button (Figure 1:<img src="../../.gitbook/assets/8.png" alt="" data-size="line">) will open up [VehicleScape DAQ](../main-menu-measurement/vehiclescape-daq/) to help configure a logger. This is the same view as found by selecting **Measurement > VehicleScape DAQ**. The **Options** button next to it opens the [Vehicle Spy options](../main-menu-tools/tools-options/).

Additional tutorials can be found by clicking the graduation cap button (Figure 1:<img src="../../.gitbook/assets/9.png" alt="" data-size="line">). It opens the online tutorials.

### Version and License Information

The type of license being used is shown in the lower right of the logon screen (Figure 1:<img src="../../.gitbook/assets/10.png" alt="" data-size="line">). The Vehicle Spy version is displayed next to the license type. The Vehicle Spy version is also displayed in the status bar (Figure 1:<img src="../../.gitbook/assets/11.png" alt="" data-size="line">).
