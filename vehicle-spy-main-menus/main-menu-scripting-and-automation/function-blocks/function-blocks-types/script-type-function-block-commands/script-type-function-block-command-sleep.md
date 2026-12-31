# Script Type Function Block Command: Sleep

### Command Description

This command forces the device running the script into a sleep state. It is only valid in scripts compiled into [CoreMini](../../../../main-menu-tools/utilities-coremini-console/) modules and then downloaded into compatible Intrepid hardware devices. When the script runs in Vehicle Spy on a PC, the command is skipped and a message is added to the Problem Log.

### Value Field Parameters

None.

### Example

The script in Figure 1 puts the device to sleep when **Receive Message 1** has not been received for 30 seconds. Step 1 clears the message's **Present** flag. If the message arrives during the wait, step 3 goes back to step 1.

![Figure 1: Example script using the Sleep command.](../../../../../.gitbook/assets/fb_sleep_example.png)
