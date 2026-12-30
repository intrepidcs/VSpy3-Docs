# Shared Features: Widgets

### Overview

Widgets in Vehicle Spy are handy programmable buttons (Figure 1) that can be activated with the mouse or keyboard. They can launch transmit messages, function blocks, and diagnostic jobs. Widgets can also display results of expressions, set values of variables, control floating panels, or show a view.

![Figure 1: Widgets are found along the bottom and right edges of the screen.](../.gitbook/assets/spyWidgets.gif)

### Widget Setup

To program a blank widget to do something, just left click on it to open the dialog shown in Figure 2. If you want to change a widget that has been previously programmed then right click on it instead and select **Edit** to get to the same setup dialog. You can also drag a transmit message onto a widget to make a widget that sends it.

1. Select what the widget does in the list.
2. Enter a **Caption**. If you like, choose a **Picture** and a **Hotkey**. A hotkey can be F6 to F12, CTRL with F1 to F12 or a number key, or a joystick button.
3. Click **Next >** and fill in the second page. It looks different for each action, as described below. Click **< Back** to return to the first page.
4. Click **OK**.

![Figure 2: Select a widget action and change its appearance.](../.gitbook/assets/spyWidgetSetup.gif)

To clear a widget, select **(None)** and click **OK**.

The hotkey of a widget that launches items or sets a value works only while Vehicle Spy is running.

### Widget Setup to Launch Transmit Messages, Function Blocks, or Diagnostic Jobs

If this is the selected widget action then the second page will look similar to Figure 3. All possible [transmit messages](../vehicle-spy-main-menus/main-menu-spy-networks/message-editor/messages-editor-receive-transmit-and-database-tables.md), [function blocks](../vehicle-spy-main-menus/main-menu-scripting-and-automation/function-blocks/), and [diagnostic jobs](../vehicle-spy-main-menus/main-menu-spy-networks/diagnostics/diagnostics-setup.md) that can be launched are shown on the left side. Use the **Filter** field to quickly find specific launch items in a long list. Double click an item in the list or use the **Add >>** button to add items to the widget action list on the right. Use the **Clear** and **Remove** buttons to clear the entire action list or remove one item at a time. One widget can support multiple launch items with a defined separation time between each item. Enter it in **Time between items (ms)**.

![Figure 3: The second page for a widget to launch something.](../.gitbook/assets/spyWidgetSetupLaunch.gif)

Function blocks and diagnostic jobs have both Start and Call actions. A Start action will start the item and then continue onto the next item (after waiting any specified time). A Call action will start the item, but wait for it to complete before continuing on to the next item.

### Widget Setup to Display an Expression

If the widget action is set to display an expression then the second page will look similar to Figure 4.

![Figure 4: The second page for a widget to display an expression.](../.gitbook/assets/spyWidgetSetupDisplayExpression.gif)

Setup the Expression value to be displayed on the widget by clicking the fx button and using the [Expression Builder](shared-features-expression-builder.md). The widget display can also be setup to change its appearance based upon a true/false expression. Select **Change the font when this expression is true**, build the expression, and choose **Make font bold** and a **Color**.

### Widget Setup to Set a Value

Simply click the Expression fx button and use the [Expression Builder](shared-features-expression-builder.md) to build a widget that will set a value when it is clicked.

### Widget Setup for Floating Panels

Choose what the widget does with [floating panels](../vehicle-spy-main-menus/main-menu-measurement/graphical-panels/floating-panels.md): **Bring all to front**, **Cascade**, or **Close All**. To open one panel, choose its name.

### Widget Setup to Show a View

With **Show View**, choose a view from the list. The list shows the views that are open. Clicking the widget brings that view to the front.
