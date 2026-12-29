# Receive ISO15765-2 Multiframe Message

Vehicle Spy has the ability to [transmit](transmit-iso15765-2-multiframe-message.md) and receive multiframe messages using the ISO15765-2 specification for CAN networks. The first few steps for setting up a receive multiframe message are the same as setting up a normal message. Set the Description, Type, Arbitration ID, and color in the Messages Editor Receive table. After that, ISO15765-2 needs to be selected from the [Multi](./) column. This tells Vehicle Spy to use the ISO15765-2 protocol for receiving this message.

In the message setup area, click the **Multiframe Setup...** button. A dialog opens for configuring the flow control frame parameters (Figure 1).

**Rx Message Filter tab:** Enables and sets up Extended addressing. The "Maximum length" option is used with CoreMini. This lets the hardware know how many bytes to expect, up to 4095. If you leave it blank, the hardware expects up to 32 bytes. This value does not need to be the exact value, but should be the correct size or larger than what you are expecting back in terms of data bytes.

**Transmitted Flow Control tab:** Sets the flow control frame Arb ID, extended address, block size, STmin, padding value, and CAN type.

* Enabled - Vehicle Spy sends flow control frames for this message. Turn this off to receive the message without sending them.
* Extended CAN identifier - turn this on if the flow control frame uses a 29 bit ID.
* CAN type - sends the flow control frame as CAN, CAN FD with BRS (Bit Rate Switch), or CAN FD without BRS.
* Block Size (BS) - requested number of frames to send per block between flow control frames (0 = no limit).
* Separation Time Minimum (STmin) - requested minimum separation time in milliseconds between each frame in a block (0 = send as fast as possible).
* Padding Character - value used to pad the flow control frame out to 8 data bytes long. Choose a value from 00 to FF, **Random Padding**, or **No Padding**.

Examples:\
Arb ID = 7E0, BS = 0, STmin = 0, Padding = none ==> flow control frame $7E0 30 00 00 (default).\
\
Arb ID = 777, BS = 5, STmin = 100, Padding = BB ==> flow control frame $777 30 05 64 BB BB BB BB BB.

**Timeouts tab:** Determines how long to wait between incoming frames before giving up. The Consecutive Frame Timeout is the maximum time allowed between consecutive frames in a block. The default is 100 ms. If the timeout is exceeded, Vehicle Spy stops receiving the message and waits for a new first frame.

![Figure 1: Click the Multiframe Setup button to see these setup tabs for the Flow Control Frame.](../../../../../.gitbook/assets/spyrecieveiso15765.gif)
