# CAN Terminal

[Embedded Tools](./) -> CAN Terminal is a feature that can be useful for developing and debugging ECUs. CAN Terminal lets you send text commands to an ECU and receive text responses from it over CAN.

![Figure 1: The CAN Terminal.](../../.gitbook/assets/spyCANTerminal.gif)

### Requirements

The connected ECU must support this type of communication:

* The text is sent as ASCII characters in the data bytes of CAN messages. A command or response can use more than one message.
* A command ends with a carriage return ($0D). A response must end with a carriage return ($0D) or a line feed ($0A).
* Commands use one CAN ID and responses use another.

### Use the CAN Terminal

1. Click **Setup....** (Figure 1: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFive.gif)) to select the network and CAN IDs. See [Set Up the CAN Terminal](can-terminal.md#set-up-the-can-terminal).
2. Turn on **Enable CAN Terminal** (Figure 1: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)).
3. Take Vehicle Spy [online](../../basic-operation-of-vehicle-spy/running-and-stopping.md).
4. Type a command in the box next to the **Send** button (Figure 1: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)), and then click **Send** or press Enter. The list keeps the commands that you have sent, so you can select them again.

The main window shows the last 500 lines. Commands that you send are green. Click **Clear** (Figure 1: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFour.gif)) to empty the window.

To send the command again and again, turn on **Repeat every (ms)** and enter the time between commands (Figure 1: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)). Vehicle Spy keeps sending the command while it is online, even if you close the view, until you turn this off.

### Set Up the CAN Terminal

You can open the setup dialog (Figure 2) only while Vehicle Spy is offline or **Enable CAN Terminal** is off.

![Figure 2: The CAN Terminal setup dialog.](../../.gitbook/assets/spyCANTerminalSetup.gif)

* **Network** - the CAN network that the ECU is on.
* **Transmit CAN ID (hex)** - the CAN ID for commands to the ECU.
* **Receive CAN ID (hex)** - the CAN ID of the responses from the ECU.
* **Extended CAN identifier** - turn this on if the CAN ID next to it is a 29 bit ID.
* **Log to file** - saves the commands and responses in a .csv file. Enter the name in **Filename** without the extension. The file is in the [Data Directory](../main-menu-tools/tools-options/options-data-directories.md). If the file already exists, new lines are added to the end.
* **Use J1939 format** - the first data byte of each message is a control byte, and the text starts in the second byte. Enter the value for the commands in **Control byte**, in hexadecimal.

These settings are saved in the setup file.
