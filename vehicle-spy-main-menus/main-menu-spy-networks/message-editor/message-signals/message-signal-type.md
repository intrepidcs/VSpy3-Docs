# Message Signal Type

The [Signals in Message](./) area at the bottom of the Messages Editor provides different ways to change the Signal Type:

* Click in the **Signal Type** column and make a pulldown list selection.
* Double click on blue signal bits to open the Edit Signal dialog (Figure 1).
* Click the ![](../../../../.gitbook/assets/fxedit.gif) button to open the Edit Signal dialog (Figure 1).

![Figure 1: The Edit Signal dialog can change the signal type for a signal in a message.](../../../../.gitbook/assets/spyinvaltype.gif)

The Edit Signal dialog customizes itself based upon the Signal Type selection. **Table 1** briefly describes each Signal Type and gives a few examples. Click on a Signal Type name to see further details for that type.

**Table 1: Signal Types**

| Signal Type                                           | Description                                                                                                                                          | Examples                                                                      |
| ----------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| [Analog](message-signal-type-analog.md)               | Continuous numbers.                                                                                                                                  | Engine RPM, Coolant Temperature, Throttle Position, Vehicle Speed             |
| [Digital](message-signal-type-digital.md)             | Binary, boolean, on/off type information.                                                                                                            | Park Brake Active, Cruise Control Active, Door Ajar                           |
| [State Encoded](message-signal-type-state-encoded.md) | List of text descriptions which equate to specific values.                                                                                           | Transaxle Shifter State (PRNDL), Power Mode                                   |
| [Text](message-signal-type-text.md)                   | ASCII text information.                                                                                                                              | VIN, Message Center                                                           |
| [DTC](message-signal-type-dtc.md)                     | Diagnostic trouble code.                                                                                                                             | Trouble codes stored in ECUs such as: "P0142 - 02 Sensor Circuit Malfunction" |
| Table Lookup                                          | Table of raw values, each with the number it is decoded to. Not supported in CoreMini.                                                               | Sensor curve given as a table                                                 |
| GMLAN                                                 | GMLAN signal types cannot be created manually. They are automatically generated from GMLAN databases that contain USDT and UUDT diagnostic messages. |                                                                               |
| ODI                                                   | ODI signals cannot be created manually. They are automatically generated from .fuclass files.                                                        |                                                                               |
