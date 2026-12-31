# Script Type Function Block Command: Load Message Data

### Command Description

This command loads byte data from a file into a [transmit message](../../../../main-menu-spy-networks/message-editor/messages-editor-receive-transmit-and-database-tables.md). You can use it to set the contents of a message before sending it out.

### Value Field Parameters

Double-click in the **Value** field to launch this command's parameter dialog box (Figure 1). There are several settings here.

![Figure 1: Parameter setup for the Load Message Data command.](../../../../../.gitbook/assets/fb_load_message_data.gif)

### Start index

The position in the file of the first byte to load. The first byte of the file is at position 0. This is specified as an [application signal](../../../application-signals/) (**Message Data Start Value** in our example in Figure 1) that should be declared ahead of time and set to the correct value.

### Length

The length of the data, in bytes, to load from the file. The file must contain all of these bytes. Again this is specified not directly but rather through an application signal (**Data Length** in Figure 1).

### Filename without extension (\*.msgbin)

This is the name of the actual file from which to load data. The file must have a **.msgbin** extension and be located in the [data directory](../../../../../basic-operation-of-vehicle-spy/data-directory.md) of the current user.

### Fast load data

This optional setting is for scripts that run in a [CoreMini](../../../../main-menu-tools/utilities-coremini-console/). When it is checked, the device keeps the data in its internal memory instead of reading it from the SD card. The data is stored in Flash if the CoreMini **Optimization Level** is **On - Use Flash**, or in RAM if not.

### Transmit message

The transmit message to receive the data:

* **Message:** The actual transmit message, selected through a drop-down box (this is **Outgoing Data Transmission** in Figure 1).
* **Byte start index:** Specifies the first byte of the transmit message into which data should be loaded. The first data byte of the message is number 0. When the script runs in Vehicle Spy, the message then ends after the last byte loaded.
* **Max length (CoreMini only):** For a script that runs in a CoreMini, the largest number of data bytes the message will need. The CoreMini reserves this much space for a message with long data, such as an Ethernet message.

### Using the Command in a CoreMini

The file is copied into the CoreMini when you compile it. If you change the file, compile the CoreMini again.

### Example

The script in Figure 2 uses the settings in Figure 1. Steps 1 and 2 set the two application signals before the **Load Message Data** command uses them. Step 4 then sends the message with the new data.

![Figure 2: Example script using the Load Message Data command.](../../../../../.gitbook/assets/fb_load_message_data_example.png)
