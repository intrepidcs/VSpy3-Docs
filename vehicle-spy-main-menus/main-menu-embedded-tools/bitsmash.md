# BitSmash

[Embedded Tools](./) -> BitSmash is a hardware mode that can "smash" or corrupt received CAN frames. An Enterprise or higher license is needed. This feature can be useful for testing how an ECU or network reacts to specific bad CAN frames due to precise control down to the bit level.

In general, the hardware waits for a certain CAN frame and then smashes bits in that frame while it is on the bus.

**Important:** Use BitSmash only on a test network. It causes errors on the network on purpose.

### Supported Hardware

| Hardware | What you can set |
| --- | --- |
| neoVI FIRE 2, and neoVI PLASMA and neoVI ION with a FIRE 2 type main board, revision 3 or later | All settings, on HS CAN and MS CAN |
| ValueCAN 4-1, 4-2, 4-2EL, 4-4, and 4-Industrial | Network, timeout, and **Check Termination** only |

The dialog shows "Connected device does not support BitSmash" for other hardware.

The CAN controller of the hardware is disabled while in BitSmash mode. As a result, the hardware can only smash received frames. It cannot smash one of its own transmit frames. To monitor the CAN bus during the smash event, use a second device or a special CAN bridging cable.

### Use BitSmash

1. Take Vehicle Spy [online](../../basic-operation-of-vehicle-spy/running-and-stopping.md) with hardware that supports BitSmash.
2. Enter the settings (Figure 1).
3. Click **Send BitSmash**.

This button does NOT transmit a smashed CAN frame. It sends the settings to the selected device. The device stays in BitSmash mode until it has smashed the number of frames that you set, or until the timeout expires. The dialog shows whether the settings were downloaded to the device. It does not show whether a frame was smashed. To check that, monitor the network.

![Figure 1: Use the BitSmash dialog after taking Vehicle Spy online with ICS hardware.](../../.gitbook/assets/BitSmash.gif)

### Settings

* **Device** - the connected device to run in BitSmash mode.
* **Network** - the CAN network to use. The list shows only the networks that support BitSmash.
* **ArbId 1** to **ArbId 4** - the arbitration identifiers of the CAN frames to smash, in hexadecimal.
* **Num ArbIDs** (1-4) - how many of the ArbIds to use, starting with **ArbId 1**. Do not leave this empty.
* **Extended 29 bit** - when checked, the ArbIds are 29 bit. Otherwise, they are 11 bit.
* **Remote** - when checked, remote frames are smashed.
* **White list** - when checked, frames with the listed ArbIds are not smashed, and other frames are.
* **Number of bits to wait** (1-157) - the first bit to smash, counted from the end of the ArbID in the raw CAN frame.
* **Number of bits to drive** (1-157) - how many bits to smash. The device drives the bus dominant for these bits.
* **Number of frames** (0-255) - how many CAN frames to smash. If this is 0, only the timeout ends BitSmash mode.
* **Timeout (ms)** - how long BitSmash mode can last. Normal hardware operation resumes after this time. The default is 5000, and the maximum is 65535.

### Check Termination

On ValueCAN 4 devices, click **Check Termination** to test the termination of the CAN network. The dialog shows the time that the bus takes to go from dominant to recessive. If it is more than 1000 ns, check the termination resistors.
