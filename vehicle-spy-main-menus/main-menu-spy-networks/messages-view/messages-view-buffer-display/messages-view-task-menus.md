# Messages View Task Menus

In the [Messages view](../), clicking on icons located just left of the main display area opens convenient menus for performing common tasks. The menu selections differ depending upon which object is clicked.

### Message Task Menu

Click on a received message icon (![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/RxMsgIcon.gif)) to see the menu shown in **Figure 1**. A received message is one that has matched a row on the Receive table in the [Messages Editor](../../message-editor/). A [database](../../../main-menu-setup/network-databases.md) message is one that has matched a row on the Database table in the [Messages Editor](../../message-editor/). Similar menu selections will appear by clicking on the icons for database messages (![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/DBaseMsgIcon.gif)), transmit messages (![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/TxMsgIcon.gif)), or any undefined mystery messages (![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/MysteryMsgIcon.gif)).

![Figure 1: The message task menu is opened by clicking on message icons in Messages view.](../../../../.gitbook/assets/spysellmsg1.gif)

The message task menu selections are straightforward. The menu only shows the selections that apply to the message you clicked.

* Filter Include/Exclude - opens a sub-menu with a list of the first six [Custom Filters](../messages-view-filter-bar/messages-view-custom-filters.md). Just select one of the custom filters and that message is immediately added to the Include or Exclude list for that filter.
* Clear Stats - is similar to the function block [Clear Stats command](../../../main-menu-scripting-and-automation/function-blocks/function-blocks-types/script-type-function-block-commands/script-type-function-block-command-clear-stats.md) on the message, except it works on all message types.
* Edit - opens the message definition in the corresponding [Messages Editor](../../message-editor/) table. For a database message, this selection is named **View**. This can be a big time saver compared to locating a message definition by searching through large tables.
* Add to Rx/Tx Messages - adds the message to the corresponding table in the Messages Editor. Another big time saver versus the user typing the information (and no chance of accidental typos). Choose **with data section** to include the data bytes, or **without data section** to leave them out.
* Copy Data Bytes/RTC - copies the data bytes or the RTC clock time of the selected message to the Windows clipboard. **Copy Data Bytes as Hex Stream** copies the data bytes as one string of hexadecimal characters.
* Edit Memo - adds a note to the message. The note is shown in the Memo/Notes [column](../messages-view-column-headers.md).
* Save Grid Data - saves the messages in the view to a .CSV file, with the columns that are currently shown. This selection is available only while the view is [paused](../messages-view-top-toolbar/pause-messages-view.md).
* Quick Transmit - takes the selected message and sends it out. It sends the most recently received data bytes for that message.
* Adjust Columns - switches to the column set that suits the protocol of the selected message. This also clears the column filters.

### Signal Task Menu

Click on a signal icon (![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/DefinedSignalIcon.gif)) to see the menu shown in Figure 2. Here is a summary of the signal task menu selections:

* Plot Signal in Signal Plot - opens the [Signal Plot](../../../main-menu-measurement/signal-views/signal-plot.md) view with the signal added to the y-axis.
* Monitor Signal - opens the [Signal List](../../../main-menu-measurement/signal-views/signal-list.md) view with the signal added in the list.
* Plot Signal in DataSpy - opens DataSpy with the signal added.
* Clear Stats - clears all signal properties (see [Expression Builder](../../../../shared-features-in-vehicle-spy/shared-features-expression-builder.md)) for the selected signal.
* Edit - opens the signal definition in the Messages Editor. This can be a big time saver compared to locating a specific signal definition by searching through large tables.

![Figure 2: The signal task menu is opened by clicking on signal icons in Messages view.](../../../../.gitbook/assets/spysellmsg2.gif)
