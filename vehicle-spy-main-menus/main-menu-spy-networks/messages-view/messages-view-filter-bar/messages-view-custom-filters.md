# Messages View Custom Filters

### Overview

Custom filters are filters that can include user defined groups of Messages, ECUs, and [Networks](../../networks/). This group can then be included or excluded in the [Filter Bar](./). [Messages view](../) supports up to 1000 custom filters.

### Details

Custom filters are located under the Messages category in the Filter Bar. By default, they are named Custom 1, Custom 2, and so on. Additional custom filters are added by clicking the **Add** button at the top of the Filter Bar. To delete a custom filter, right click on it and select **Remove Message Filter**.

As with the other standard filters, clicking in the first column to the right of the filter name activates the filter (![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/chkFilter.gif)). Clicking in the second column to the right reverses the filter (![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/xFilter.gif)).

Edit the filter by clicking the pen icon in the third column to the right of the custom filter title (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)). Clicking the icon opens the Setup Filter dialog shown in **Figure 1**.

In the Setup Filter dialog, give the filter a custom name by typing in the **Name of filter** field (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFive.gif)). The new name replaces the default name, such as Custom 1, in the Filter Bar after you press **OK** (see Figure 3). Renaming a filter is especially useful when working with several filters.

Next, define the filter. The first step is to select a data source from the list on the left side of the dialog (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)). They include: Rx Messages, Database, Tx Messages, Networks, ECUs, and Misc. Details about each data source can be found below in **Table 1**. When selecting a data source from the list, available items (messages, signals, etc.) will be shown in the central window in a tree (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)).

Two controls above the tree help you find an item:

* **Sort by** groups the messages by **Networks** or by **Nodes**. It is available for Rx Messages, Database, and Tx Messages.
* **Search** shows only the items that match the text you type. For messages, it checks the message name, the message ID, and the signal names. You can use the wildcards **\*** and **?**. The **Clear** button next to it empties the search. Search does not apply to Misc.

To add items to your filter, select them in the tree and press the **Add To Included List** button (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFour.gif)) or the **Add To Excluded List** button. You can also drag items from the tree to either list, or double click an item to add it to the **Included items** list. Selecting a signal adds the message that contains it.

A filter can contain both included and excluded items, but an item can only be in one list at a time. Drag an item from one list to the other to move it. Excluded items are checked first, so a message that matches both lists is excluded. If the Included items list is empty, the filter matches every message that is not excluded.

To remove an item, select it in its list and press the **Remove** button under that list. The **Clear** button under a list removes all of its items.

When the filter is finished, press the **OK** button to return to the Messages view.

![Figure 1: Building a Custom Filter for the Messages view.](../../../../.gitbook/assets/spymoncustomfilter.gif)

### Filtering by ECU

To filter by [ECU](../../../main-menu-setup/ecus-view/), select **ECUs** as the data source (Figure 2:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)). When you add an ECU to the **Included items** or **Excluded items** list, its messages are shown under it (Figure 2:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)) in two groups: **Transmitted** and **Received**. Either group is shown only if the ECU has messages of that kind. Clear the **Received** checkbox (Figure 2:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)) to move the messages the ECU receives to the other list. The checkbox is gray when only some of those messages are in the list.

Press the **OK** button when the filter is finished.

![Figure 2: A custom filter for one ECU.](../../../../.gitbook/assets/custom-filter-ecu.png)

### Using the Filter

In the Filter Bar, click in the green checkmark column next to the filter name (Figure 3:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)) to activate the filter. The Messages view now shows only the messages that match the filter.

![Figure 3: The custom filter is active in the Messages view.](../../../../.gitbook/assets/custom-filter-active.png)

**Table 1: Custom Filter Data Sources**

| Data Source                        | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Rx Messages, Database, Tx Messages | A list of all messages and signals defined for each network in the [Messages Editor](../../message-editor/) or [Database](../../../main-menu-setup/network-databases.md).                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Networks                           | A list of [Networks](../../networks/).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ECUs                               | A list of [ECUs](../../../main-menu-setup/ecus-view/) in each network.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Misc                               | <p>List of Message properties includes:</p><table><thead><tr><th>Name</th><th>Description</th></tr></thead><tbody><tr><td>Network</td><td>Any network message.</td></tr><tr><td>Errors</td><td>Any message that has an error.</td></tr><tr><td>Transmit</td><td>Any transmit Message.</td></tr><tr><td>Any Change</td><td>Any message with data that has changed.</td></tr><tr><td>Length Mismatch</td><td>Any message with length mismatch.</td></tr><tr><td>No Change</td><td>Any message with data that has not changed.</td></tr><tr><td>No Match</td><td>Any message which wasn't identified.</td></tr></tbody></table> |
