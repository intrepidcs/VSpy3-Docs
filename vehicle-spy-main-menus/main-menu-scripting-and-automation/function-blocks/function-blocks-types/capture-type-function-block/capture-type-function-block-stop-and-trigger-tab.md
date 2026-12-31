# Capture Type Function Block: Stop and Trigger Tab

### Overview

The **Stop and Trigger Tab** of a [Capture Type Function Block](./) is where the most important options are set for the block. It is here that we specify the primary method of data collection, determining when and how data will be captured. We also tell Vehicle Spy how much data we want to store, and set trigger options for trigger-based captures.

This tab contains a number of parameter sets, some of which are displayed or hidden depending on what is selected in the collection mode drop-down box. Figure 1 shows an example of the **Stop and Trigger Tab** as it appears with the **Collect before and after a trigger expression** collection method selected (which we chose since this method uses all of the available settings).

![Figure 1: Capture Block Stop and Trigger Tab showing all settings.](../../../../../.gitbook/assets/capture_block_stop_and_trigger_tab.gif)

### Collection Method

This drop-down box (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)) is the most important setting for any capture block, as it determines its basic behavior. Table 1 summarizes the six collection methods, and also shows which sets of parameters are enabled for each method.

**Table 1: Sample applications of capture type function blocks**

| Collection Method | Description | Capture Size / Pre Trigger | Trigger Expression | Post Trigger Options | Advanced Trigger Options | Trigger (Control and Notification) Options |
| --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Collect in a circular buffer | Captures data in a buffer; when the buffer fills, new messages overwrite the old ones. This continues until some action is taken to save the current data in the buffer. | ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/checkmark.gif) |  |  |  |  |
| Collect in a one-shot buffer | Fills the buffer with captured data one time. | ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/checkmark.gif) |  |  |  |  |
| Collect before and after a trigger expression | Data is collected in a circular buffer until a trigger expression evaluates as **True**. After the trigger, additional data is captured, allowing data surrounding the event to be saved. | ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/checkmark.gif) | ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/checkmark.gif) | ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/checkmark.gif) | ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/checkmark.gif) | ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/checkmark.gif) |
| Collect before and after a manual trigger | <p>Data is collected in a circular buffer until a manual trigger event, after which additional data is captured. A manual trigger can be initiated in a number of ways:</p><ul><li>Clicking the <a href="../../function-block-list.md">Trigger button</a> for the capture block.</li><li>Using a <a href="../script-type-function-block-commands/script-type-function-block-command-function-block-action.md">Function Block Action command</a> within a <a href="../script-type-function-block.md">function block script</a>.</li><li>Pressing an assigned hotkey (see below).</li></ul> | ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/checkmark.gif) |  | ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/checkmark.gif) |  | ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/checkmark.gif) |
| Stop on expression | Data is collected continuously until a trigger expression evaluates as **True**. |  | ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/checkmark.gif) |  |  |  |
| Manual stop | Data is collected continuously until the function block is stopped, by the user, by a script, or when Vehicle Spy goes offline. The data is always saved with **Stream to disk** (see the [Storage Tab](capture-type-function-block-storage-tab.md)). |  |  |  |  |  |

In a [CoreMini](../../../../main-menu-tools/utilities-coremini-console/), only **Collect in a one-shot buffer** and **Manual stop** can be used. To capture data around a trigger on a device, use [VehicleScape DAQ Standalone Logging](../../../../main-menu-measurement/vehiclescape-daq/vehiclescape-daq-standalone-logging-tab/).

### Capture Size / Pre Trigger

This box (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)) specifies how much data the buffer holds, either as a **Number Of Messages** or **For a Length of Time (seconds)**. It is present for all collection methods except for **Stop on expression** and **Manual stop**, which don't use a fixed size. For the two trigger-based methods it is named **Pre Trigger**, and it sets how much data is kept from before the trigger.

### Trigger Expression

This option appears for the two collection methods that are dependent on an expression being evaluated (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)). Press the ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/Functionbutton.gif) button to open the [Expression Builder](../../../../../shared-features-in-vehicle-spy/shared-features-expression-builder.md), where you can define the trigger expression.

### Post Trigger Options

For collection methods where data is collected both before and after a trigger, this area is where we specify what should be done after the trigger occurs (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFour.gif)). There are two main options here:

* **Number Of Messages:** A specific number of messages is collected after the trigger.
* **For a Length of Time:** Data is collected after the trigger occurs for the number of seconds specified.

The post-trigger data is added to the pre-trigger data. For example, if **Pre Trigger** is set to 5,000 messages and **Post Trigger** is set to 1,000 messages, the saved file contains up to 5,000 messages from before the trigger and 1,000 messages from after it.

### Advanced Trigger Options

The **Collect before and after a trigger expression** collection method offers additional options (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFive.gif)) for determining how Vehicle Spy determines that a triggering event has occurred:

* **Trigger when expression is true:** Trigger when the expression evaluates as **True**. This is the default option. You can optionally set a period of time over which the expression must continuously evaluate as **True** for the trigger to activate.
* **Trigger when expression changes:** Trigger when the expression changes from its previous value.
* **Trigger when expression increases / decreases / changes:** Trigger when the value of the expression increases, decreases, or changes in either direction by **more than**, **less than**, or **exactly** the amount you enter.

### Trigger Control and Notification Options

These settings (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smSix.gif)) provide additional input and output options for trigger-based collection:

* **Hotkey:** You can select a [hotkey](../function-blocks-hotkeys.md) (function key, key combination or joystick button) that will trigger collection when it is pressed.
* **Event Sound:** Select a .wav sound file, and it will be played when collection is triggered. This is useful for informing a user that the trigger has occurred when triggering based on an expression.
