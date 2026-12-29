# J1939 DTC Monitor

Use the [Embedded Tools](./) -> J1939 DTC Monitor to simulate or view J1939 DM1 messages. **Enable J1939** must be on in the Tools -> Options, [Spy Networks tab](../main-menu-tools/tools-options/options-spy-networks-tab/) to see this selection.

DM1 messages are sent by J1939 ECUs to report their active DTCs (Diagnostic Trouble Codes) and related warning lamp status. DM1 messages have a PGN (Parameter Group Number) of 65226 ($FECA) and are sent every second.

The view contains two areas. The DM1 Settings area on the left is for simulating DM1 messages (Figure 1). The DM1 Messages area on the right is for viewing DM1 messages (Figure 2). Before you simulate or view DM1 messages, use **Network** at the bottom of the DM1 Messages area to choose which [Network](../main-menu-spy-networks/networks/setup-a-network.md) to work with.

### Simulate J1939 DM1 Messages (Figure 1)

Build the DM1 messages while Vehicle Spy is offline. Click a branch in the DM1 tree to select it, and then right-click to see what you can do with it.

![Figure 1: Use the DM1 Settings area and right mouse menu to simulate J1939 DTCs.](../../.gitbook/assets/spyJ1939DTCMonitor.gif)

1. Click **DM1**, and then right-click and select **Add** to add a source, which is a simulated ECU. Select the **Source Type**, enter an **Address** in decimal, from 0 to 253, and select the lamp status. Each source must have a different address.
2. Click the source, and then right-click and select **Add** to add a DTC. Enter these values, and leave **Active** on:
   * SPN - Suspect Parameter Number (0 to 524,287). Each DTC of a source must have a different SPN.
   * FMI - Failure Mode Indicator (0 to 31).
   * OC - Occurrence Count (0 to 127).
3. Take Vehicle Spy [online](../../basic-operation-of-vehicle-spy/running-and-stopping.md). The DM1 messages are sent only while the J1939 DTC Monitor view is open. It can be behind another tab.

Only active DTCs are sent. If a source has no active DTCs, no DM1 message is sent for it. Use **Activate** and **Deactivate** in the right mouse menu to change one DTC, or all of the DTCs of a source. While Vehicle Spy is online, you can do this only for one DTC at a time.

Use **Copy** and **Paste** to make copies of sources and DTCs. A copy gets the next free address or SPN.

The DM1 messages are saved in the setup file if the J1939 DTC Monitor view is open when you save. **Flash Lamp Status** and **Network** are not saved, so set them again after you open the setup file.

### View J1939 DM1 Messages (Figure 2)

The DM1 Messages area is similar to the [Messages view](../main-menu-spy-networks/messages-view/), but shows only DM1 messages.

![Figure 2: Use the DM1 Messages area to view J1939 DTCs.](../../.gitbook/assets/spyJ1939DTCMonitor2.gif)

* **Scroll** / **Stack** - shows the current display mode. Click it to change the mode. In Scroll mode, each new message is added to the list, which keeps the last 50 messages. In Stack mode, there is one entry for each source address.
* **Pause** / **Start** - freezes and unfreezes the view. Messages that arrive while the view is paused are not shown later.
* **Clear** - clears the view. The Messages view is not affected.
* **Expand All** and **Contract All** - open and close all branches to show or hide the lamp status and DTCs.
* **Message Timeout for clear** - how many seconds a source can be silent before Vehicle Spy no longer counts it as active. The default is 5. The source stays in the view. This is used with the [Text API](../../vehicle-network-interface-hardware/vehicle-spy-text-api/).
