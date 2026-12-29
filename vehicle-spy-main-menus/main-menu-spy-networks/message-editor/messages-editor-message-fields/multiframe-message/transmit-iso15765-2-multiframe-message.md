# Transmit ISO15765-2 Multiframe Message

Vehicle Spy has the ability to transmit and [receive](receive-iso15765-2-multiframe-message.md) multiframe messages using the ISO15765-2 specification for CAN networks. The first few steps for setting up a transmit multiframe message are the same as setting up a normal message. Set the Description, Type, Arbitration ID, and color in the Messages Editor Transmit table. After that, ISO15765-2 needs to be selected from the [Multi](./) column. This tells Vehicle Spy to use the ISO15765-2 protocol for sending this message. Next, enter in the data bytes B1 to B7. PCI (Protocol Control Information) bytes do not need to be entered in the data byte fields. An example of the **PCI bytes** are below.

Frame 1 -> ArbID 123 Data bytes: **10 0A** 01 02 03 04 05 06\
Frame 2 -> ArbID 123 Data bytes: **21** 07 08 09 0A

The bold bytes in the above example are the PCI bytes. Vehicle Spy is smart enough to enter PCI bytes by itself. All that needs to be entered for the example is 01 02 03 04 05 06 07 08 09 0A. All bytes past B7 get entered in using the [Extra Bytes](../message-data-bytes/transmit-long-messages.md) dialog shown in Figure 2, where up to 65000 more data bytes can be entered. To open it, double click on B8 and click the **...** button shown in Figure 1, or double click the **More Data** cell.

Leave the **Len** field blank to let Vehicle Spy work out the message length from the data bytes and signals.

![Figure 1: The "..." button opens the Extra Bytes dialog.](../../../../../.gitbook/assets/spyLongMsgSelect.gif)

![Figure 2: The Extra Bytes dialog allows the entry of up to 65000 more data bytes.](../../../../../.gitbook/assets/spyTxLong.gif)

To continue setting up the multiframe transmit message, click the **Multiframe Setup...** button in the message setup area. This will open the setup dialog shown in Figure 3.

**Transmitted Message tab:** Configures padding and enables and sets up Extended addressing. For a CAN FD message, "Maximum frame size (TX_DL)" sets the largest number of bytes in each frame, from 8 to 64.

**Flow Control Filter tab:** Sets the flow control frame Arbitration ID that Vehicle Spy should expect before sending the rest of the message. If nothing is specified then any flow control frame can maintain the multiframe transmission. "CAN type" limits the filter to CAN or CAN FD frames and to 11 bit or 29 bit IDs. "Enable extended addressing filter" also checks the extended address of the flow control frame.

**Timeouts tab:** The "Flow Control Timeout" tells Vehicle Spy how long to wait for the flow control frame before giving up. The default is 100 ms. If the timeout is exceeded, Vehicle Spy will stop trying to send the multiframe message data. The "Flow Control FS=Wait Timeout" determines how long Vehicle Spy will wait for the flow control frame following a flow control wait command. The default is 3000 ms.

![Figure 3: Click the Multiframe Setup button to see these setup tabs for the transmit multiframe message.](../../../../../.gitbook/assets/spyISO15765MFsetup.gif)
