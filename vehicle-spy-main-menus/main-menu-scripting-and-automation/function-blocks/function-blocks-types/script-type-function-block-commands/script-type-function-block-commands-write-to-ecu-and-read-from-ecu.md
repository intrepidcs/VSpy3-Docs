# Script Type Function Block Commands: Write To ECU and Read From ECU

### Command Description

Use these commands to write and read single values in an ECU with CCP or XCP:

* **Write To ECU** sets the value of an [MEP](../../../../main-menu-measurement/mep-xcp-ccp-memory-edit-protocol/) item and writes it to the ECU.
* **Read From ECU** reads an MEP item from the ECU and updates its value in Vehicle Spy.

Both commands are in the command list only when the setup has an ECU in [MEP Setup](../../../../main-menu-measurement/mep-xcp-ccp-memory-edit-protocol/mep-setup/). They work with single values, not with curves and maps, and they are not supported in a [CoreMini](../../../../main-menu-tools/utilities-coremini-console/).

If Vehicle Spy is still connecting to the ECU, the script waits at the command.

### Value Field Parameters

Double-click the **Value** cell of the command to open the [Expression Builder](../../../../../shared-features-in-vehicle-spy/shared-features-expression-builder.md).

**Write To ECU** (Figure 1):

1. Click **MEP** in the list on the left, and then select the item to write.
2. Click **Pick Set Value** to put the item in the **Value To Set** field.
3. Enter the value to write in the **Expression** field. This can be a number or an expression.

![Figure 1: Setup for the Write To ECU command.](../../../../../.gitbook/assets/fb_write_to_ecu.png)

**Read From ECU** (Figure 2) has no **Expression** field. Select the item to read, and then click **Pick Set Value**.

![Figure 2: Setup for the Read From ECU command.](../../../../../.gitbook/assets/fb_read_from_ecu.png)

The item's **Value** property is enough for both commands. The **ECU Value** property is for other commands, such as [Set Value](script-type-function-block-command-set-value.md); see [MEP Properties](../../../../../shared-features-in-vehicle-spy/shared-features-expression-builder.md#mep-memory-edit-protocol-properties).

### Example

The script in Figure 3 writes the value 50 to the calibration item **Value_1** once. It then reads **Measurement_1** from the ECU, waits five seconds, and repeats the read.

![Figure 3: Example script that writes a value to an ECU and then reads another one every five seconds.](../../../../../.gitbook/assets/fb_write_read_ecu_example.png)
