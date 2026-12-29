# Spy Networks Tab: J1850 VPW Mode

The [Tools](../../) -> [Options](../), [Spy Networks](./) tab lets you select how the J1850 VPW headers are handled as shown in Figure 1.

* **GM Class 2 three byte header** - the header has three bytes (PT, Trgt, Src). This is the default.
* **Chrysler single byte header** - the header has one byte (ID).

The J1850 VPW Mode setting affects many areas of Vehicle Spy, including [Messages](../../../main-menu-spy-networks/messages-view/messages-view-column-headers.md) view and the [Messages Editor](../../../main-menu-spy-networks/message-editor/messages-editor-message-fields/). When decoding signals, for example, a reference to the first data byte (B1) of a J1850 message actually means a reference to byte 2 in Chrysler mode or to byte 4 in Class 2 mode.

The mode is saved in the setup file, so opening another setup can change it. Changing the mode also clears the messages that Vehicle Spy discovered automatically.

![Figure 1: Selecting the J1850 VPW Mode.](../../../../.gitbook/assets/spyVPWMode.gif)
