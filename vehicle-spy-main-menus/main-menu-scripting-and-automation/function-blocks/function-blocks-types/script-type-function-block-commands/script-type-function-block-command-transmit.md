# Script Type Function Block Command: Transmit

### Command Description

This command allows a [transmit message](../../../../main-menu-spy-networks/message-editor/messages-editor-receive-transmit-and-database-tables.md) to be sent from within a function block. It is commonly used in automation and simulation tasks.

### Value Field Parameters

Double-click in the **Value** field to show a list of all defined transmit messages, grouped by network, so you can select the one you want to transmit (Figure 1). To find a message in a long list, type part of its name in the **Search** box. Naturally, this command cannot be used if there are no transmit messages in the current setup; you will only be able to select **(None)** and Vehicle Spy will show the error **Transmitting an unknown message**.

![Figure 1: Selecting a message with the Transmit command.](../../../../../.gitbook/assets/fb_transmit.gif)

### Example

The script in Figure 2 sends **CAN Message A**, waits 50 ms, and sends **CAN Message B**. It then waits one second and repeats.

![Figure 2: Example script using the Transmit command.](../../../../../.gitbook/assets/fb_transmit_example.png)
