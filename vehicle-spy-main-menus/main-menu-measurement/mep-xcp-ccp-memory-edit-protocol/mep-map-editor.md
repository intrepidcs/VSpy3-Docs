# MEP Map Editor

Use the MEP Map Editor (Figure 1) to view and edit calibration maps from ECUs that support CCP/XCP. Open it by double clicking a map item in the A2L file data item tree on the [MEP Setup](mep-setup/) view. **Measurement > MEP (XCP/CCP) > Map Editor** also opens the editor. It needs a Professional license.

![Figure 1: Use the Map Editor to view and edit ECU calibration maps.](../../../.gitbook/assets/spyMEPMapEditor.gif)

One map item is displayed in each instance of the editor window. The A2L file defines a map as a two dimensional array with x and y axes. The editor displays the map item using a data table and a 3D plot of that data. The last button on the toolbar shows or hides the plot. To rotate the plot, drag it. To zoom, hold Shift and drag up or down, or hold Shift and turn the mouse wheel. To move the plot, hold Ctrl and Shift and drag it. To go back to the original view, right click and select "Reset Chart".

The two dimensional array data can always be edited. The cells for the x and y axes themselves may or may not have edit capability depending upon how they are defined in the A2L file. The axes can be simple read-only arrays of element numbers as shown in Figure 1. The axes can also be complex arrays of data with read-write capability just like the two dimensional array. There are many ways to change and edit the data in the table, but they generally fall into two categories: Manual and Automatic.

**Manual Methods to Change Map Data**

When MEP is connected to the ECU, Vehicle Spy also writes the values that you type, drag, or paste to the ECU.

* Direct Edit - simply double click the cell and type in the desired value.
* Drag a point - drag a point in the plot up or down. Press Esc before you release the mouse button to cancel.
* Copy and Paste - select cells, then right click and select "Copy" or "Paste". Paste fills only the cells that you selected. You can copy cells to and from a spreadsheet.
* Update - uploads map data from the ECU. Right click and select "Update".
* "Force upload from ECU" button - uploads all data from the ECU. Just click this button on the MEP Setup, [Properties](mep-setup/mep-setup-properties.md) tab.

**Automatic Methods to Change Map Data**

* Upload Memory on Characteristic Open - uploads map data from the ECU after the map item is opened in the editor. Enable this feature on the MEP Setup, [Properties](mep-setup/mep-setup-properties.md) tab.
* On Start Memory Load, Upload from ECU - uploads all data from the ECU every time Vehicle Spy goes online in MEP mode. Enable this feature on the MEP Setup, [Properties](mep-setup/mep-setup-properties.md) tab.
* Update Rate - uploads data from the ECU at a periodic rate. Right click then select "Update Rate" and the desired rate.

To write all of the calibrations in MEP to the ECU at once, click the "Force download to ECU" button on the MEP Setup, [Properties](mep-setup/mep-setup-properties.md) tab.

### Data Display Modes

The buttons along the bottom of the Map Editor change how the data is displayed. Use the hexadecimal, decimal, ASCII, and binary modes to see the data in those formats with all A2L file conversion methods applied. Use the Raw Memory (hex) and Raw Value (decimal) selections to see the data BEFORE any A2L file conversion methods are applied.

To change the conversion or the number format of an axis, right click then select "Edit Formula" and the axis. The Z axis is the map data.
