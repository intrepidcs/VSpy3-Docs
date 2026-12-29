# Messages View Filter Bar

![Figure 1: The Filter Bar.](../../../../.gitbook/assets/speedfilter2.gif)

Vehicle Spy offers many ways to filter data. One of these ways is the **Filter Bar.**\
\
The Filter Bar (Figure 1) is located on the left side of the [Messages view](../). To hide the Filter Bar or show it again, click the arrow button on its right edge. With just a click you can activate any of Vehicle Spy's standard filters. Single, multiple, and [custom filters](messages-view-custom-filters.md) are supported. It is easy to focus on just the information that interests you.\
\
**How it works:**\
\
Vehicle Spy maintains two separate circular buffers for the Messages view. One of the buffers is unfiltered and contains everything while the other buffer is filtered according to the Filter Bar and any [column filter](../messages-view-column-filters.md) settings.\
\
The Filter Bar can include and exclude messages. Messages are always excluded first and then included. An excluded message is never shown, even if it also matches an included item. If you only exclude items, no messages are shown, so include at least one item as well.\
\
For example in **Figure 1**, Vehicle Spy is including HS CAN and SW CAN messages while excluding J1850 VPW messages.\
\
**Turning the filter on and off:**\
\
You can turn the Messages view filter on and off by clicking the **Filter** button (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)) in the top left corner. Tapping [predefined function key](../../../../shared-features-in-vehicle-spy/shared-features-predefined-function-keys.md) **F3 then F** will also work.\
\
When the filter is on, the button is highlighted as shown in **Figure 1** and only filtered messages are included in the display and contents of saved buffer files.\
\
When the filter is off, all messages are included in the display and contents of saved buffer files.\
\
**Creating a Filter:**\
\
You can build your filter in the Filter Bar quickly and easily. Include an item in the Filter Bar by clicking in the first box to the right of the item name. A check mark will appear (![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/chkFilter.gif)) in the box and the item name will turn green. The check mark means to include that item in the filter. To exclude an item, click the second box to the right of the item name. An X will appear (![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/xFilter.gif)) and the item name will turn red. Selecting an item also turns the filter on. Clicking on a checkmark or an X a second time will clear the filter selection (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)).\
\
**Categories of Filters:**\
\
The **arrows** next to the category names expand and contract all items in a category (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)).

**Table 1** describes the major categories in the Filter Bar.

| **Category** | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Networks     | Filters for physical [networks](../../networks/). Only the networks in use are listed. Click the eye icon in the **Networks** row to show or hide the other networks.                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Messages     | Powerful custom filters that work on messages, signals, or ECUs. Custom filters must be included or excluded in the Filter Bar to work. Click the pen icon to the right of the filter name to set up a [custom filter](messages-view-custom-filters.md).                                                                                                                                                                                                    |
| Data Types   | <ul><li>Network - all networks. This filter is typically included when using exclude filters in the Networks category.</li><li>Transmit - any message transmitted by Vehicle Spy.</li><li>Errors - any message that has an error.</li><li>Changing - any message with data that has changed.</li><li>No Match - any message not found in the <a href="../../message-editor/messages-editor-overview.md">Messages Editor</a>.</li><li>Completed Msg - long messages that have been completely received, such as J1939 multi-packet messages.</li><li>PDU - any message that contains PDUs.</li></ul> |
| GMLAN, Chrysler, or Ford | <p>Filters for specific messages like diagnostics and network management. These categories are shown only when the matching option is enabled under OEM Specific Features in Tools -> Options, <a href="../../../main-menu-tools/tools-options/options-spy-networks-tab/">Spy Networks tab</a>:</p><ul><li>GMLAN - <strong>General Motors</strong></li><li>Chrysler - <strong>Enable KWP2000</strong></li><li>Ford - <strong>Enable GGDS</strong></li></ul> |
