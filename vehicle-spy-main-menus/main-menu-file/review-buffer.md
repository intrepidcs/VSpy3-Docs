# Review Buffer

The [File](./)> Review Buffer selection can open standard (.CSV) or binary (.VSB) format Vehicle Spy buffer files for review. Other file formats are also supported. A browser dialog will open to the user's [Data Directory](../../basic-operation-of-vehicle-spy/data-directory.md). Select a file format and a buffer file and the [Messages view](../main-menu-spy-networks/messages-view/) will automatically open in scrolling mode displaying the buffer contents.

To see message and signal definitions applied to the buffer, first select a [Database](../main-menu-setup/network-databases.md) or use the [Messages Editor](../main-menu-spy-networks/message-editor/), then use Review Buffer to open the file.

Review Buffer can also be opened using the Messages view [bottom toolbar](../main-menu-spy-networks/messages-view/messages-view-bottom-toolbar/).

When a .VSB file is opened, Vehicle Spy will display a dialog that asks how to decode the data (Figure 1). The **Load the platform from the file** option (Figure 1: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)) will prompt to save your current setup and load a fresh Vehicle Spy workspace using a .VSDB database file to decode the messages. This option works well when reviewing data that was captured using [VehicleScape DAQ](../main-menu-measurement/vehiclescape-daq/). The **Keep the current platform** option (Figure 1: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)) will use the current Vehicle Spy setup and database to decode the data.

**Auto sort by ascending timestamps** (Figure 1: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)) is on by default and sorts the messages by time when the whole file is loaded into memory.

If the file is large for the memory available on the PC, a second dialog asks how to load it. **Stream the file from disk** reads the data as it is needed. It handles very large files and is recommended for large captures, but some features are not available, for example time stamp sorting. **Load the whole file into memory** makes all features available but demands more memory from the PC.

![Figure 1: Open Message File dialog](../../.gitbook/assets/spyreviewbuffer.gif)
