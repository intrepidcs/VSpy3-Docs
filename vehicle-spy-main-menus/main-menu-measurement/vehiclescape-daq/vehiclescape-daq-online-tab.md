# VehicleScape DAQ: Online Tab

The Online tab is where all of the configuration work and settings in [VehicleScape DAQ](./) come together for [PC Logging](vehiclescape-daq-pc-logging-tab.md). Switching from other VehicleScape DAQ tabs to this one will automatically take Vehicle Spy [online](../../main-menu-run.md). Depending on the selected settings, logging may or may not automatically commence as well.

A sample of the Online tab with logging active can be seen in Figure 1. The interface is mostly divided into a left half for signals and a right half for diagnostics. The controls for logging and for the DAQ job are at the top of the tab. The DTC controls are at the bottom right.

![Figure 1: The VehicleScape DAQ Online Tab.](../../../.gitbook/assets/spyVScapeOnlineTab.gif)

### Log / Stop Logging

The button at the top left of the screen (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)) allows logging to be turned on or off, changing from **Log** to **Stop Logging** depending on current logging status. It is available while the DAQ is running. Logging can also be toggled on or off by pressing the **F2** key.

The time that logging begins depends on the setting of the **Start Logging** parameter under [PC Logging](vehiclescape-daq-pc-logging-tab.md). If it is set to **Start Automatically**, then logging will begin as soon as Vehicle Spy goes online (including when the Online Tab is clicked.) If the setting is **Start Manually**, logging must be initiated using the **Log** button; for **Trigger when expression is true**, logging will begin when the expression evaluates to **True**; for **Trigger when expression changes**, it will begin when the value of the expression changes.

The text next to the button shows whether Vehicle Spy is logging and how many lines it has collected. Click the **Data** button at the top right to open the log file.

### Signals List

The left half of the screen (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)) shows a real-time display of signals that were selected for the DAQ project under the [Channels Tab](vehiclescape-daq-channels-tab.md).

This area continues to update even while logging is disabled, making it similar to the [Signal List](../signal-views/signal-list.md) view. To find a signal, type part of its name in the box above the list. The **Clear** button next to the box shows all signals again.

The [right-click menu used in the Channels Tab](vehiclescape-daq-channels-tab.md#selected-channels-right-click-menu) is accessible here as well, providing a number of convenient options. For example, use **Rate** to change how often a diagnostic item or an MEP [A2L file data item](../mep-xcp-ccp-memory-edit-protocol/mep-setup/#a2l-file-data-item-tree-refer-to-figure-1) is requested, and then click **(Re)start**. Use **Copy** to copy a snapshot of the live data to the clipboard.

### Diagnostic Tweaker

This side of the screen (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)) shows diagnostic information that VehicleScape DAQ is automatically requesting for you. The Diagnostic Tweaker window shows the diagnostic setup and results of diagnostic requests to the specific ECUs for VehicleScapeDAQ. The Tweaker is shown by default. To hide it, right-click in the Tweaker window and uncheck **Diagnostic Tweaker**. To show it again, right-click in the signals list and select **Show diagnostic tweaker**.

### Additional Controls

The first two controls are at the top of the tab. The others are below the Diagnostic Tweaker:

* **(Re)start Button:** Manually starts or restarts the DAQ job (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFour.gif)).
* **Stop Button:** Manually stops the DAQ job, including logging (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFive.gif)).
* **DTC Code Request Rate (ms):** Specifies how often fault code requests are sent (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smSix.gif)). The default is 2000 ms.
* **Mask... Button:** Use this button (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smSeven.gif)) to open a dialog box that will allow you to view and change DTC status mask bits (Figure 2). GMLAN and ISO 14229 each have their own mask.
* **Single shot diagnostics:** When checked (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smEight.gif)), the DAQ requests each GMLAN and ISO 14229 item once and then stops. Click **(Re)start** to request them again.

![Figure 2: DTC Status Mask dialog box.](../../../.gitbook/assets/spyVScapeOnlineTab_status_mask.gif)
