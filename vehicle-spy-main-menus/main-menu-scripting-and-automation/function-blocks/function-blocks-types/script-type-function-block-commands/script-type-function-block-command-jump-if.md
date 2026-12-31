# Script Type Function Block Command: Jump If

### Command Description

This command evaluates a supplied expression, and if it is **True**, immediately directs Vehicle Spy to continue the script at the step number provided.

**Jump If** differs from **Jump To** in that the jump only occurs if the expression is **True**. It can be used to conditionally control the flow of execution of a function block script, such as skipping certain commands based on a signal value.

Note that excessive use of **Jump If** and **Jump To** commands can make a script difficult to understand. In many cases, an [If / Else / Else If / End If](script-type-function-block-commands-if-else-else-if-end-if.md) structure can accomplish the same task with code that is easier to understand.

### Value Field Parameters

Double-clicking the **Value** field brings up a dialog box (Figure 1) to set two command parameters: the expression to evaluate, and the step to branch to if the expression is **True**.

* **Expression:** Press the ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/Functionbutton.gif) button to launch the [Expression Builder](../../../../../shared-features-in-vehicle-spy/shared-features-expression-builder.md), where you create the expression.
* **Step to jump to:** Enter the number of the step. It must be a step that exists in the script.

![Figure 1: Setting the expression to evaluate and destination step number for the Jump If command.](../../../../../.gitbook/assets/fb_jump_if.gif)

When you insert, paste or delete steps before the destination step, Vehicle Spy updates the step number, so the command still jumps to the same step.

### Example

The script in Figure 2 checks every 100 ms if a message has arrived. When it has, step 1 jumps to step 4, and the script sends a reply. Otherwise, steps 2 and 3 wait and go back to step 1.

![Figure 2: Example script using the Jump If command.](../../../../../.gitbook/assets/fb_jump_if_example.png)
