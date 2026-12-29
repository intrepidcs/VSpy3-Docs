# Message Signals

Vehicle network messages contain raw data with signal information. Vehicle Spy allows decoding of this signal information from received messages and encodes this information into transmit messages. Signal definitions must always be associated with a message.

**Figure 1** shows the **Signals In Message** area, located near the bottom of the [Messages Editor](../). Signals in the selected message can be seen and changed here. Click the **+ or - buttons** (Figure 1: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)) to add or remove signals in a message. The number on the **+** button is the length in bits of the signal it adds. It starts at 8. To add a signal with another length, click the arrow on the **+** button and choose 1, 8, 16, 32, 64, or 128 bits. The button then keeps that length. A 1 bit signal is added as a Digital signal, and the other lengths are added as Analog signals. Each new signal starts after the last signal in the message.

Use the up and down arrow buttons to change the order of the signals in the list. You can remove and reorder signals only while Vehicle Spy is offline. Signals in the **Database** and **PDU** tables cannot be changed.

Every signal in the message has a row showing its Description and Type. To edit the signal name, double click on it and type a new one. To change the [signal type](message-signal-type.md), double click its Type cell to open the Edit Signal dialog, and then choose the **Signal Type**. To cut, copy, paste, or delete signals, right click in the list.

Blue colored cells in each row represent the signal's bit length and bit position within the message. Signal position can be adjusted (Figure 1: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)) by dragging the signal back and forth along the row. Signal length can be changed in a similar way by dragging on either edge of the signal (Figure 1: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)). The blue bits turn brown while the signal position or length are being dragged. Hold Ctrl while you drag a signal to keep its start on a byte boundary.

The grid shows up to the first 64 bytes of a message, or 256 bytes on Ethernet and I2C networks. Signal position or length that goes beyond this must be specified using the Edit Signal dialog. To open the Edit Signal dialog, click the **Edit...** button (Figure 1: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFour.gif)) or double click on the blue signal bits. Use [Live Edit](live-edit.md) (Figure 1: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFive.gif)) to see raw data and decoded signals within the signal editor itself while Vehicle Spy is online. Turn on **Show Index** to show the key and the index of each signal.

![Figure 1: Use the Signals in Message area near the bottom of the Messages Editor to edit signal information.](../../../../.gitbook/assets/spyindecode.png)

As signals are moved around and change their lengths the colors will change near the top where the bit numbers are shown (Figure 2). The colors can quickly help show conflicts that may require further attention.

![Figure 2: Use these colors to help you avoid mistakes while editing message signals.](../../../../.gitbook/assets/spyindecode2.gif)

Refer to **Table 1** to see what each color indicates.

**Table 1: Signal Editor Color Coding**

| Color  | Condition          | Details                                                                                      |
| ------ | ------------------ | -------------------------------------------------------------------------------------------- |
| Gray   | Unused bit.        | Bits are undefined.                                                                          |
| Green  | No conflicts.      | Bits defined by 1 signal equation.                                                           |
| Yellow | Possible conflict. | Bits defined by 2 or more signal equations.                                                  |
| Purple | Defined in table.  | Bits defined by [Message Data Bytes](../messages-editor-message-fields/message-data-bytes/). |
| Red    | Conflict.          | Bits defined by equation and Message Data Bytes.                                             |
| Orange | Possible conflict. | Bits defined by a signal on this Ethernet tab and by a signal on another Ethernet tab.       |

Some signal types have unique characteristics that become clear while using the signal editor grid. [Digital](message-signal-type-digital.md) signals are 1 bit long. [Text](message-signal-type-text.md) signals are a multiple of 8 bits long and byte aligned. [DTC](message-signal-type-dtc.md) signals are 16 bits long and byte aligned.

Other signal parameters like [analog value type](message-signal-type-analog.md), [state table values](message-signal-type-state-encoded.md), endianness, [format](message-signal-format-and-units.md), min, max, [units](message-signal-format-and-units.md), scaling, and J1939 settings can also be edited. Double click on the blue signal bits or press the **Edit...** button (Figure 1: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFour.gif)) to open the Edit Signal dialog customized to the selected signal type.
