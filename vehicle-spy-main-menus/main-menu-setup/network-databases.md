# Network Databases

Network databases can be configured using the **Setup> Network Databases** menu selection or by selecting the **Network Databases** icon ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/NetworkDatabase.gif) from the Menu Bar.

The Database Platforms view (Figure 1) is divided into two main sections. At the top, notice the **Current Platform** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)). A platform is a group of network databases. Each network database defines all messages for a given network like HSCAN, MSCAN, etc. You can create multiple platforms and quickly switch between them as needed. Two buttons sit just to the right of the **Current Platform** drop down: **Save Platform Changes** and **Setup Platforms** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)). **Save Platform Changes** saves the changes you made and loads the databases again. This button glows red when there are unsaved changes. **Setup Platforms** opens a dialog to add, rename, copy, or remove platforms. Shortcuts to **Save Platform Changes** ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/saveplatformchanges.gif) and **Setup Platforms** ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/setupplatforms.gif) can also be found on the Menu Bar.

If no platform is selected, click **Press to create or select a Platform**. You can change the platform and its databases only while Vehicle Spy is offline.

Just below the **Current Platform** section are three tabs:

#### Network Databases:

On the left side of the Network Databases tab is a list of possible networks (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)). To add or change networks, click **Modify Networks** below the list to open the [Networks view](../main-menu-spy-networks/networks/). When a network in the list is selected, the right half of the tab switches to setup fields for that network. The fields depend on the type of network. Some networks, such as Ethernet and FlexRay, need an Enterprise license.

Use the **Databases for Network** list (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFour.gif)) to choose the databases for the selected network. Click **Add...** and choose the database type from the menu:

* **DBC:** A standard DBC file. Other DBC types, such as **Chrysler DBC**, are also on the menu. **GMLAN DBC** and the **J1939 DBC** types appear when General Motors or J1939 is enabled on the [Spy Networks tab](../main-menu-tools/tools-options/options-spy-networks-tab/) of **Tools > Options**. Use **J1939 DBC (PGN Offset)** if the IDs in the file are full 29-bit J1939 IDs, and **J1939 DBC (no PGN offset)** if they hold only the PGN.
* **Vehicle Spy (VS3 / VSDB):** A Vehicle Spy setup file or message database. With a setup file, Vehicle Spy uses its Receive message table as a database.
* **Protobuf:** A .proto file.
* **wBMS JSON:** A JSON file for a wBMS network.
* **EthCC XLS:** An EthCC .xls file. This type appears only for Ethernet networks.

Then choose the file. For every type except **EthCC XLS**, you can choose more than one file at a time. Use **Up** and **Down** to change the order of the databases, and **Remove** to take one out of the list.

For a FlexRay network, use **FIBEX Database File** to choose a FIBEX (Field Bus Exchange) file. Click **Browse...** to select the file, or **Clear** to remove it.

For a LIN network, use **LIN LDF Database File** to choose an LDF file. Click **Open in LDF Tool** to view or edit the file. Click **Create Schedule Table Function Blocks** to create [Function Blocks](../main-menu-scripting-and-automation/function-blocks/) that help you simulate LIN nodes. This button needs a Professional license. If you just added the LDF file, click **Save Platform Changes** first.

For a CAN network, use **Network UEF Database Name** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFive.gif)) to choose the network name from the UEF file that belongs to this network. Select **This network is the high speed OBDII CAN network** if the network carries OBDII diagnostics. If J1939 is enabled in **Tools > Options**, you can also choose which parts of a J1939 ID Vehicle Spy ignores when it matches messages.

![Figure 1: The Network Databases tab with the DW CAN 01 network selected.](../../.gitbook/assets/spynetworkdatabase1.gif)

#### ARXML/ UEF/ VSDB Support:

Use the **ARXML/ UEF/ VSDB Support** tab (Figure 2) to choose databases for the whole vehicle. This tab needs a Professional license.

* **Vehicle VSDB Database File:** Click **Browse...** to choose a Vehicle Spy message database (.vsdb). Click **ARXML...** to import AUTOSAR files (.arxml) into this database. If no file is chosen, Vehicle Spy names the new database after the platform.
* **Vehicle UEF Database File:** Click **Browse...** to choose a GMLAN UEF file. Click **Configure** to match the networks in the UEF file to your Vehicle Spy networks.

Click **Clear** to remove a file.

![Figure 2: Selecting a vehicle UEF database file.](../../.gitbook/assets/spynetworkdatabase2.gif)

#### Diagnostics:

The **Diagnostics** tab (Figure 3) is where a Vehicle Spy diagnostic database is specified. These files have a GMD extension and hold information on diagnostic parameters like DIDs, PIDs, DPIDs, CPIDs, memory addresses, etc. The diagnostic parameters can be manually created within Vehicle Spy or imported from other diagnostic database file formats like A2L, ODX, MDX, or GDX using the [ECUs view](ecus-view/). Information in the GMD database is used for [Snapshot](../main-menu-spy-networks/snapshot.md) and the [Diagnostics Setup](../main-menu-spy-networks/diagnostics/diagnostics-setup.md) view in Vehicle Spy. Click **Browse...** to select an existing file. Click **Create New...** to make a new file. **Clear** removes all ECUs and database messages, so Vehicle Spy asks you to confirm first.

![Figure 3: Selecting a Vehicle Spy diagnostic database.](../../.gitbook/assets/spynetworkdatabase3.gif)
