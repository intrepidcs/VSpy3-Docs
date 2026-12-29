# Text API Terminal

Text API is an alternate method of manipulating Vehicle Spy. The Text API Terminal lets you type Text API commands and see the responses, so it is a good way to learn and test commands. For more information on Text API, see [Vehicle Spy Text API](../../vehicle-network-interface-hardware/vehicle-spy-text-api/).

To open it, choose [Scripting and Automation](./) -> Text API Terminal.

![Figure 1: The Text API Terminal.](../../.gitbook/assets/text-api-terminal.png)

### Send a Command

1. Click in the terminal. The **vspy$** prompt shows where your command goes.
2. Type a command, such as **start**. To read a value, add a question mark, such as **AutoDetectHardware?**.
3. Press Enter. The response is green if the command worked, or red if it did not.

As you type, the **Terminal** tab shows a suggestion in gray. Press Tab to accept it. If there is more than one choice, press Tab twice quickly to list them all.

Press the Up and Down arrow keys to bring back commands that you sent before. To copy text, select it with the left mouse button. To paste text at the prompt, click the right mouse button.

### Terminal Commands

These commands help you find your way around in the **Terminal** tab:

| Command | What it does |
| --- | --- |
| **ls** | Lists what is available at the current level. |
| **cd** _name_ | Goes into an object or collection, so that you do not have to type its name in each command. The prompt shows where you are. |
| **cd ~** | Goes back to the top level. |
| **clear** | Clears the terminal. |

### Buttons

From left to right, the buttons at the top right of the view make the text larger, make the text smaller, switch between light and dark colors, list what is available (the same as **ls**), and clear the terminal.

### Remote Servers

The **Terminal** tab sends commands to the Vehicle Spy that you are using. Each remote server that you add in [Options: Text API Options](../main-menu-tools/tools-options/options-text-api-options.md) has its own tab. The tab shows **[connected]** when you can send commands to that server.
