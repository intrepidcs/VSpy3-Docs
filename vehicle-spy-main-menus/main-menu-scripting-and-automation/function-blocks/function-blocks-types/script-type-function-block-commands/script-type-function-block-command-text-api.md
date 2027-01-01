# Script Type Function Block Command: Text API

### Command Description

This command allows [Text API](../../../../../vehicle-network-interface-hardware/vehicle-spy-text-api/) commands to be sent by a function block.

### Value Field Parameters

Double-click in the **Value** field to bring up the dialog in Figure 1, where you can set up the parameters for the command you want to send.

![Figure 1: Text API command dialog box.](../../../../../.gitbook/assets/fb_text_api.gif)

### Expression

Press the ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/Functionbutton.gif) button to build the command string using the [Expression Builder](../../../../../shared-features-in-vehicle-spy/shared-features-expression-builder.md). This can be a literal string or can be formed from signal values.

### Assign result to application signal (optional)

Results returned from sending the **Text API** command can be assigned to an application signal by selecting it here. A text application signal receives the result as text. Any other application signal receives it as a number.

### Remote server

Use this optional drop-down box to send the command to a different computer or copy of Vehicle Spy. The list shows the remote servers set up on the [Text API tab of the Options](../../../../main-menu-tools/tools-options/options-text-api-options.md).

### Text API Commands in a CoreMini

In a script that runs in a [CoreMini](../../../../main-menu-tools/utilities-coremini-console/), this command supports only a few Text API commands, such as **appsave** and **apprestore** for [saving and restoring application signals](../../../application-signals/application-signals-save-and-restore.md). A CoreMini ignores the others.

### Example

The script in Figure 2 asks Vehicle Spy if **Auto-Detect Hardware** is on. The result is stored in the application signal **Command Result**, which step 2 then checks.

![Figure 2: Example script that uses the result of a Text API command.](../../../../../.gitbook/assets/fb_text_api_example.png)
