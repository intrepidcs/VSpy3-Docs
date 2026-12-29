# VehicleScape DAQ: Channels Tab

The [VehicleScape DAQ](./) Channels Tab is where signals are selected to be logged. Note that the term "channel", as used in VehicleScape DAQ, is equivalent to the term "signal" used elsewhere in Vehicle Spy.

The Channels Tab is split into a left side and right side, as shown in Figure 1.

![Figure 1: The VehicleScape DAQ Channels Tab.](../../../.gitbook/assets/spyvscapedaqchannels.gif)

### Channels List

Use the area on the left side of the screen to search for and select signals from a list (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)). The list is a compilation of signals from various sources, including the platform, ECU diagnostics, Messages Editor, MEP A2L file data items, and application signals.

The signal list can be filtered by entering text into the search field (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)) or by clicking the diagnostics button (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)) and selecting a diagnostic category in the network/ECU tree. Separate several search words with commas to show only the signals that match all of them. You can also use the wildcards **\*** and **?**. The **Clear** button removes the filter.

Multiple items can be highlighted by Ctrl+clicking individual entries or Shift+clicking to highlight a group. Then use the **Selected >>** button to select a set of highlighted signals, or **All >>** to select all signals that match the search. You can also double-click a signal, or drag it to the list on the right.

Right-click the list for more commands. **Add with Options...** adds the highlighted signals and sets their rate or decimation, and the collections they belong to, in one step.

The **Paste list** button (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFour.gif)) can speed up signal selection when working with a huge list of signals. First, copy to the clipboard a list of line-delimited signal names from any source, such as a column in a spreadsheet. Next, click the **Paste list** button and Vehicle Spy will attempt to select all signals that match the clipboard entries. Names without a match are added to the selected channels in red, and are also listed in the Problem Log. Clear the search field first, because signals hidden by the search are not added.

### Polling / Decimation Setup

This area is in the upper right part of the screen (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFive.gif)). The **Low**, **Normal** and **High** values are times in milliseconds, so a smaller value is faster. They are used in two ways:

* **Polling:** How often Vehicle Spy or the logger requests a polled item. Examples are ISO 14229 identifiers and memory data, and MEP A2L items that are not assigned to a DAQ event.
* **Decimation:** How often a standalone logger stores a normal bus message that is set to a **Decimation** rate.

Click **Advanced...** to open the **Advanced Channel Options** dialog box:

* **Physical DTC request rate (ms):** How often DTCs are requested from each ECU. Click **Mask...** to choose the DTC status bits.
* **Perform functional DTC requests:** Turns on functional DTC requests in a standalone logger. Set how often they are sent in **Functional DTC request rate (ms)**, and choose the CAN or Ethernet network in **Functional request network**.
* **Tester Present off:** Stops the Tester Present messages that are sent to the ECUs.
* **Accelerated polling:** Speeds up channels that have a polling rate of 0 ms in a standalone logger. This uses more CoreMini space.
* **Additional polling rates:** Adds three more rates: **Custom1**, **Custom2** and **Custom3**.
* **Show VehicleScape DAQ decodings in Messages View:** Shows the decoded DAQ data in the Messages view. With this option on, Vehicle Spy goes offline and online again after you change the DAQ.

If GMLAN is enabled under [OEM Specific Features](../../main-menu-tools/tools-options/options-spy-networks-tab/), then items from GM CAL files can be loaded by clicking **CAL File...** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smSeven.gif)).

### Selected Channels For Test

The main area on the right side of this tab (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smEight.gif)) displays the signals that have been selected to be logged. The **Rate** column shows how often a diagnostic or MEP item is requested. The **Decimation** column shows how often a normal bus message is stored by a standalone logger. To change them, use the [right-click menu](#selected-channels-right-click-menu).

Type in the box under a column heading to filter the list by that column. Click a column heading to sort the list, and click **Reset Sorting** to go back to the original order.

The **Set Export Order** button (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smSix.gif)) defines the ordering of signals in CSV and MAT signal [export files](../../main-menu-tools/utilities-extract-export/utilities-export-vsb-to-other-formats.md). It numbers the signals in the order that they are shown. You can also drag a signal to a new place while the list is not sorted.

The area below the list shows the ECUs that the selected channels belong to. Select an ECU to see how many of its items use each rate.

Use the **Remove All** button at the bottom of this area (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smNine.gif)) to clear the entire list, or the **Remove** button to remove the highlighted signals. Vehicle Spy asks you to confirm first. Both buttons are available only while Vehicle Spy is offline.

NOTE: There is no undo for the **Remove All** and **Remove** buttons. Copying the selection to a text editor before clearing or removing may save re-entering previous deleted signals.

### Selected Channels Right-Click Menu

Right-clicking in the **Selected Channels for Test** area will bring up a right-click context menu with a number of helpful commands (Figure 2). These options are explained in Table 1; some are also available on the [Online Tab](vehiclescape-daq-online-tab.md).

![Figure 2: Right-click context menu for the Selected Channels For Test area.](../../../.gitbook/assets/spyVScapeChannelsRtClickMenu.gif)

**Table 1: Selected Channels Right-Click Context Menu Commands and Options**

| Menu Selection          | Description                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Rate | Sets how often a diagnostic or MEP item is requested. The options depend on the item. See Table 2 for details. |
| Decimation | Sets how often a standalone logger stores a normal bus message. See Table 2 for details. The setting applies to all selected signals of the same message. |
| Change condition | <p>Selects which Standalone Logging <a href="vehiclescape-daq-standalone-logging-tab/standalone-logging-collections-and-methods/">collections</a> the signal belongs to. Choose <strong>Always collect</strong>, or <strong>Only collect when one of these collections are active</strong> and check the collections.<br><br>A polled item is requested only while one of the checked collections is active. An ISO 14229 item with a <strong>Periodic</strong> rate, or an MEP item on a CCP/XCP DAQ event, is stored only in the checked collections.<br><br>An asterisk (*) after the condition means that the item is stored in other collections as well. Point at the cell to see the reason.</p> |
| Pack at half precision  | If an item's **Rate** is set to **Periodic** or **DPID**, this option packs only the signal's top half most significant bytes into a dynamic DPID. Enabling this option allows more items to be packed, at the cost of precision.                                                                                                                                                                                                                     |
| Copy DID to ECU(s)...      | Copies a DID definition from one "real" ECU to another in the [diagnostic database](../../main-menu-setup/ecus-view/).                                                                                                                                                                                                                                                                                                                        |
| Move DID to ECU...         | <p>Use this command to copy DIDs from a base/virtual/GMRDB ECU with DID definitions to "real" ECUs that need DID definitions in the <a href="../../main-menu-setup/ecus-view/">diagnostic database</a>. The base/virtual/GMRDB ECU DID list will remain unchanged after using this menu selection.<br><br><strong>Note:</strong> Allowed only for ISO 14229 DIDs with the source being a base/virtual/GMRDB ECU with USDT request ID = 0.</p> |
| Remove selected | Removes the selected signals from the list without copying them to the clipboard. |
| Cut                     | Cuts the selected signals from the list and copies their information to the clipboard.                                                                                                                                                                                                                                                                                                                                                        |
| Copy | Copies the signal information to the clipboard in a tab-delimited format that can be pasted into a spreadsheet application. This feature can also take a snapshot of live data on the [Online tab](vehiclescape-daq-online-tab.md). |
| Paste | Pastes previously cut or copied signals into the list. |
| Paste Special... | Applies settings of the copied signal to the selected signals. Choose any of **Rate / Priority**, **Store on Change** and **Condition**. If you copied several signals, the settings come from the first one. |
| Show diagnostic tweaker | Shows the Diagnostic Tweaker on the right side of the [Online tab](vehiclescape-daq-online-tab.md). This command is available only on that tab. |
| Set Export Order        | Sets the ordering of signals in CSV and MAT signal [export files](../../main-menu-tools/utilities-extract-export/utilities-export-vsb-to-other-formats.md).                                                                                                                                                                                                                                                                                   |
| Set high resolution Live Data rate | Sets a rate, in milliseconds, at which a standalone logger reports the selected signals as Live Data. Clear the value to turn this off. |
| Signal Plot | Opens the selected signal in [Signal Plot](../signal-views/signal-plot.md). |
| Signal Monitor | Opens the selected signal in [Signal List](../signal-views/signal-list.md). |

**Table 2:** Rate and Decimation Options for Selected Channels

| Option | Description |
| ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Rate: High / Normal / Low (Polling) | <p>Sets the periodic rate of one shot requests sent for this item. The times come from the <strong>Polling / Decimation Setup</strong> area.<br><br>Defaults (ms): <strong>High = 0 / Normal = 150 / Low = 500</strong></p><ul><li>GMLAN DPID = job $AA/01</li><li>GMLAN PID = job $22</li><li>GMLAN Memory Data = job $23</li><li>ISO 14229 DID = job $22 (only if ISO15765 not needed)</li><li>ISO 14229 Memory Data = job $23</li><li>MEP A2L item = CCP/XCP memory read</li></ul> |
| Rate: Custom1 / Custom2 / Custom3 (Polling) | Three more polling rates. They are shown when **Additional polling rates** is checked in the **Advanced Channel Options** dialog box. |
| Decimation: High / Normal / Low | A standalone logger stores the message at this rate. The times come from the **Polling / Decimation Setup** area. |
| Decimation: High / Normal / Low or OnChange | As above, and the logger also stores the message when its data changes. |
| Decimation: None | No decimation. Every message is stored. |
| Rate: CCP/XCP DAQ Events | <p>Selects an ECU event schedule defined in an A2L file. This is known as <a href="../mep-xcp-ccp-memory-edit-protocol/data-acquisition-with-ccp-xcp.md">event based DAQ'ing</a>.<br><br>Allowed only for MEP A2L items.</p> |
| CCP/XCP Event Decimation Setup | Opens a dialog box where you set the decimation of each CCP/XCP DAQ event. |
| <p>Rate: Periodic (ISO 14229) or DPID (GMLAN)<br>Fast / Medium / Slow</p> | <p>Sets the periodic DPID schedule rate that this item is packed in.<br><br>Per GMW3110 specification (ms): <strong>Fast = 25 / Medium = 200 / Slow = 1000</strong></p><ul><li>GMLAN DPID = job $AA 04/03/02</li><li>GMLAN PID = job $2C + $AA 04/03/02</li><li>GMLAN Memory Data = job $2D + $2C + $AA 04/03/02</li></ul><p>Per ISO 14229 specification (ms): <strong>"Vehicle-Manufacturer-Specific"</strong></p><ul><li>ISO 14229 DID = job $2C + $2A 03/02/01</li><li>ISO 14229 Memory Data = job $2C + $2A 03/02/01</li></ul>                                                                        |
