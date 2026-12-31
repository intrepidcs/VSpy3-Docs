# Script Type Function Block Command: Clear History

### Command Description

This command clears all receive and transmit message history, but only activates while [Messages View](../../../../main-menu-spy-networks/messages-view/) is visible, or upon switching to that view after the command is run. It also clears the messages shown by message displays on [Graphical Panels](../../../../main-menu-measurement/graphical-panels/).

### Value Field Parameters

None. The **Value** field always shows **Messages View**.

### Example

The script in Figure 1 clears the message history once a minute, so that [Messages View](../../../../main-menu-spy-networks/messages-view/) shows only recent messages. It repeats until the function block is stopped.

![Figure 1: Example script using the Clear History command.](../../../../../.gitbook/assets/fb_clear_history_example.png)
