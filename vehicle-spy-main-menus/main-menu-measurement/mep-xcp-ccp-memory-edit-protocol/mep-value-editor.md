# MEP Value Editor

Use the MEP Value Editor (Figure 1) to view and edit calibration values from ECUs that support CCP/XCP. Open it from **Measurement >** [**MEP (XCP/CCP)**](./) **> Value Editor**, or by double clicking value items in the A2L file data item tree on the [MEP Setup](mep-setup/) view. It needs a Professional license.

In addition to double clicking, value items can be added to the editor using drag and drop. Drag a group to add all of the value items directly in it. To remove a value item, left click it to highlight its row then right click and select "Remove". You can also press/hold the keyboard shift and control keys while left clicking to highlight groups of value items to be removed.

![Figure 1: Use the Value Editor to view and edit ECU calibration values.](../../../.gitbook/assets/spyMEPValueEditor.gif)

To open another Value Editor, click the forms button in the lower left corner and select **Add New Value Characteristic Editor**.

Each value item in the editor has a row with its Name, Value, Units, ECU / A2L source, memory Address, Size in bytes, and Long Identifier (the description from the A2L file). The only data in the table that can change or be edited are the Value cells. There are many ways to change and edit the values, but they generally fall into two categories: Manual and Automatic.

### Manual Methods to Change Values

When MEP is connected to the ECU, Vehicle Spy also writes the values that you type to the ECU.

* Direct Edit - simply double click the Value cell and type in the desired value.
* Update - uploads value from the ECU. Left click to highlight the row then right click and select "Update".
* "Force upload from ECU" button - uploads all values from the ECU. Just click this button on the MEP Setup, [Properties](mep-setup/mep-setup-properties.md) tab.

### Automatic Methods to Change Values

* Upload Memory on Characteristic Open - uploads value from the ECU after the value item is added to the editor. Enable this feature on the MEP Setup, [Properties](mep-setup/mep-setup-properties.md) tab.
* On Start Memory Load, Upload from ECU - uploads all values from the ECU every time Vehicle Spy goes online in MEP mode. Enable this feature on the MEP Setup, Properties tab.
* Update Rate - uploads all values in the editor from the ECU at a periodic rate while the editor is visible. Right click then select "Update Rate" and the desired rate.
* Calculate from an expression - updates the value at a periodic rate with a calculated signal, and writes it to the ECU when it changes. Left click to highlight the row then enable the checkbox for this feature (bottom of Figure 1) and enter a periodic rate in milliseconds. Once enabled, double click the Value cell and use the [Calculated Signal Editor](../../../shared-features-in-vehicle-spy/shared-features-calculated-signal-editor/) to create the signal.

To write all of the calibrations in MEP to the ECU at once, click the "Force download to ECU" button on the MEP Setup, [Properties](mep-setup/mep-setup-properties.md) tab.

### Value Display Modes

To change the conversion or the number format of a value, right click its row and select "Edit Formula".

The buttons along the bottom of the Value Editor change how the values are displayed. Use the hexadecimal, decimal, ASCII, and binary modes to see the values in those formats with all A2L file conversion methods applied. Use the Raw Memory (hex) and Raw Value (decimal) selections to see the values BEFORE any A2L file conversion methods are applied.
