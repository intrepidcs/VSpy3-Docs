# Message Signal Type Digital

Setup a digital signal (1/0, on/off, true/false, etc) by setting the [Signal Type](message-signal-type.md) pulldown to **Digital** in the Edit Signal dialog (Figure 1).

![Figure 1: Use the Edit Signal dialog to define a digital signal in a message.](../../../../.gitbook/assets/spyindecodedigital.gif)

The Start [Bit Position or Byte:Bit](understanding-bit-and-byte-bit-positions.md) identifies where the signal is in the message. The signal position can also be changed by just dragging the blue bit around in the [Signals in Message](./) area. Digital signals are always 1 bit long, so the Length is always fixed at this value.

The signal's [Format](message-signal-format-and-units.md) is selected from a pulldown list at the bottom of the dialog. If the list does not have the format desired (such as Right/Left), type in the desired format that corresponds with binary 1/0. Enter the text for 1 first, then a slash, and then the text for 0. Vehicle Spy adds the new format to the list.

The Advanced and ECUs tabs work the same way as they do for [analog signals](message-signal-type-analog.md#advanced-tab), but the J1939 settings are not available.
