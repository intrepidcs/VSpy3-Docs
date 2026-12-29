# Messages View Setup

Setup [Messages view](../) by clicking the **Setup ...** button (Figure 1) in the [bottom toolbar](./). A setup dialog will open.

![Figure 1: Press the Setup button to open a setup dialog.](../../../../.gitbook/assets/spymintorsetup1.gif)

The setup dialog (Figure 2) is divided into an area labeled **General**, as well as a tabbed area with four tabs: **Column Setup**, **Custom Dissectors**, **Fonts and Colors**, and **Display**.

Click **OK** to keep your changes. Click **Cancel** to undo every change made since the dialog was opened.

### General

The **Number of messages in history** specifies how many messages Vehicle Spy can collect before rolling over and overwriting the oldest messages. The default is 50,000 and the minimum is 100. This setting is used by the [buffer progress display bar](../messages-view-buffer-display/buffer-progress-display.md).

For example, assume the buffer is 10,000 messages. When message 10,001 is received then message 1 is discarded. For much more flexible buffer collection see the [Function Blocks](../../../main-menu-scripting-and-automation/function-blocks/) feature of Vehicle Spy. The Messages view buffer size is only adjustable when Vehicle Spy is offline.

### Column Setup Tab

A column set is a named group of columns. Select the set to change from the list at the top of the tab, or use the buttons next to the list to add, rename, or remove a set.

* **Fields available** - All of the columns you can add. Select a field and click **Add>>**, or double click the field.
* **Fields selected** - The columns in the current set, in the order they are shown. Use the buttons below the list to remove a field or move it up or down.
* **Defaults** - Restores the default fields of a built-in column set, such as CAN/CAN FD. The button is gray when the current set has no default fields to restore, for example a set that you added or renamed. In Figure 2, the button is gray because the example uses an older column set.
* **Clear** - Removes every field except the first one.

For more information on column sets, see [Messages View Column Headers](../messages-view-column-headers.md).

![Figure 2: The Messages View Setup dialog has General and Column Setup areas.](../../../../.gitbook/assets/spymintorsetup2.png)

### Custom Dissectors Tab

Here you can add or remove custom message dissectors written in the Lua scripting language. Click **Add** to select one or more Lua files. To remove a dissector, select it in the list and click **Remove**. Dissectors can only be added or removed when Vehicle Spy is offline.

### Fonts and Colors Tab

Here you can change the font used for the messages view, as well as the default foreground and background color of the messages view.

* **Font:** Select the desired font. It is recommended to choose a monospaced font such as Consolas, Courier New, Terminal, or System. With other fonts, the message bytes will not be properly aligned in the messages view.
* **Size:** Select the desired font size.
* **Foreground color:** The default text color in the messages view.
* **Background color:** The default background color for the messages view.
* **Highlight bar color:** The default color for the highlight bar in the messages view.

![Figure 3: The Fonts and Colors tab in the Messages View Setup](../../../../.gitbook/assets/spymintorsetup3.png)

### Display Tab

**Show the complete ISO15765 message in the DataBytes column** controls how multi-frame ISO15765 messages are shown. When it is enabled, the DataBytes column shows the data from the reassembled message, up to the first 280 bytes. The Len column shows the full length of the message. When it is disabled, the DataBytes column shows only the bytes of the last frame of the message, and the Len column shows the length of that frame. This option is enabled by default.
