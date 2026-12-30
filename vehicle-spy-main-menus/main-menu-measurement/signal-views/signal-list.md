# Signal List

Use the Signal List to display Vehicle Spy signal values in real time (Figure 1).

![Figure 1: A Signal List displaying example vehicle data.](../../../.gitbook/assets/spySignalsList.gif)

### Signal Groups

Like the [Signal Plot](signal-plot.md), the Signal List feature works with _signal groups_, or collections of signals. New groups are created by clicking on the ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/add_signal_group.gif) button, while groups are removed by clicking the ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/delete_signal_group.gif) button (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)). Signal groups are edited by clicking the **Select Signals** button and using the [Expression Builder](../../../shared-features-in-vehicle-spy/shared-features-expression-builder.md). You can select signals only while Vehicle Spy is offline. To choose a different signal group, select it from the drop-down list to display signal values of that group in the list.

The button to the right of the ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/delete_signal_group.gif) button copies the selected group. You can also drag a signal from the [Messages view](../../main-menu-spy-networks/messages-view/) and drop it on the list to add it to the group.

Note that the same signal groups are shared between the Signal List and [Signal Plot](signal-plot.md) features in Vehicle Spy.

### Signal List Controls

The forms button at the right end of the toolbar opens a menu. Select **Add New Signal List** to open another Signal List window, or select an open one to show it. The Signal List font size can be increased and decreased by using the font size change buttons (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)). **Copy To Clipboard** copies the name and value of each signal as text.

The DataSpy button shows the **DataSpy\_MonitorGroup** signal group, and creates it if it does not exist. This group holds the signals for DataSpy. Each signal can be in it only once, and it cannot be shown in the Signal Plot.

The main display area (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)) lists the selected signal group and the values of the associated signals. A signal that has not been received shows **Signal Not Present**. The short line in the **Update** column rotates each time the signal is updated. A gray bar in this column shows where the value is between the minimum and maximum of the signal.

Signals can be quickly removed or copied using the right-click menu. Press/hold the keyboard shift or control keys and left-click to highlight signals, then right-click:

* **Remove Signal** or **Remove Signals** removes the highlighted signals from the group.
* **Copy To** copies them to the end of another signal group. This is available only while Vehicle Spy is offline.
