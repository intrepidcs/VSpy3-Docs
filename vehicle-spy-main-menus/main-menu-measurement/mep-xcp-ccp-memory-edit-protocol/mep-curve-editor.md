# MEP Curve Editor

Use the MEP Curve Editor (Figure 1) to view and edit calibration curves from ECUs that support CCP/XCP. Open it by double clicking a curve item in the A2L file data item tree on the [MEP Setup](mep-setup/) view. **Measurement > MEP (XCP/CCP) > Curve Editor** also opens the editor. It needs a Professional license.

![Figure 1: Use the Curve Editor to view and edit ECU calibration curves.](../../../.gitbook/assets/spyMEPCurveEditor.gif)

One curve item is displayed in each instance of the editor window. The A2L file defines a curve as a one dimensional array with an x-axis. The editor displays the curve item using a two row data table and an x-y plot of that data. The last button on the toolbar shows or hides the plot. To zoom, hold Shift and drag up or down in the plot, or hold Shift and turn the mouse wheel. To move the plot, hold Ctrl and Shift and drag it.

The one dimensional array (y-axis) in the table can always be edited. The x-axis data may or may not have edit capability depending upon how the x-axis is defined in the A2L file. The x-axis can be a simple read-only array of element numbers as shown in Figure 1. The x-axis can also be a complex array of data with read-write capability just like the y-axis. There are many ways to change and edit the data in the table, but they generally fall into two categories: Manual and Automatic.

**Manual Methods to Change Curve Data**

When MEP is connected to the ECU, Vehicle Spy also writes the values that you type, drag, or paste to the ECU.

* Direct Edit - simply double click the cell and type in the desired value.
* Drag a point - drag a point in the plot up or down. Press Esc before you release the mouse button to cancel.
* Copy and Paste - select cells, then right click and select "Copy" or "Paste". Paste fills only the cells that you selected. You can copy cells to and from a spreadsheet.
* Update - uploads curve data from the ECU. Right click and select "Update".
* "Force upload from ECU" button - uploads all data from the ECU. Just click this button on the MEP Setup, [Properties](mep-setup/mep-setup-properties.md) tab.

**Automatic Methods to Change Curve Data**

* Upload Memory on Characteristic Open - uploads curve data from the ECU after the curve item is opened in the editor. Enable this feature on the MEP Setup, [Properties](mep-setup/mep-setup-properties.md) tab.
* On Start Memory Load, Upload from ECU - uploads all data from the ECU every time Vehicle Spy goes online in MEP mode. Enable this feature on the MEP Setup, [Properties](mep-setup/mep-setup-properties.md) tab.
* Update Rate - uploads data from the ECU at a periodic rate. Right click then select "Update Rate" and the desired rate.

To write all of the calibrations in MEP to the ECU at once, click the "Force download to ECU" button on the MEP Setup, [Properties](mep-setup/mep-setup-properties.md) tab.

### Data Display Modes

The buttons along the bottom of the Curve Editor change how the data in the table is displayed. Use the hexadecimal, decimal, ASCII, and binary modes to see the table data in those formats with all A2L file conversion methods applied. Use the Raw Memory (hex) and Raw Value (decimal) selections to see the table data BEFORE any A2L file conversion methods are applied.

To change the conversion or the number format of an axis, right click then select "Edit Formula" and the axis.
