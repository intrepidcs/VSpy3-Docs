# Script Type Function Block Command: Stop

### Command Description

This command immediately stops the execution of the function block script in which it is located. It can be used at the end of a script to negate the default looping behavior of script type function blocks, or in the middle of a script to stop under specific conditions (such as encountering an error).

### Value Field Parameters

None.

### Example

The script in Figure 1 uses **Stop** in both ways. If the **Error Flag** application signal is 1 after the first message, step 4 stops the script before the second message is sent. Otherwise, step 7 stops the script at the end, so that it runs only once.

![Figure 1: Example script using the Stop command.](../../../../../.gitbook/assets/fb_stop_example.png)
