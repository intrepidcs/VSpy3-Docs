# Messages View Column Filters

### Overview

In addition to the [Filter Bar](messages-view-filter-bar/), the [Messages view](./) can be filtered further with column filters. Column filters affect the display and the contents of saved buffer files, just like the Filter Bar does. They are also turned on and off using the **Filter** button at the top of the Filter Bar.

Column filters are located in the row of blank fields just below the [column headers](messages-view-column-headers.md) as seen in **Figure 1**. The Filter text at the far left of that row is black when the Filter button is on and gray when it is off. The header of a column that has a filter is shown in green.

![Figure 1: Column filters can be applied using pulldown lists and entry fields.](../../../.gitbook/assets/spymoncolumnfilters.gif)

Column filters provide a fast and efficient way to sort through hundreds of messages without setting up a custom filter. Each column has its own filter and multiple columns can be filtered at the same time. Vehicle Spy supports two methods of column filtering.

### Column Filters Using the Pulldown List

Pulldown list column filter selections are automatically created by Vehicle Spy as a buffer is collected. To access the list, click twice in the blank field below the column header you want to filter, so that an arrow appears. Then click the arrow to see the pulldown list filter selections like that shown in the Description column in **Figure 1**. The list contains the unique data items from the messages now in the view, up to 1000 items. Click on one of the filters and press **Enter**. The filter name fills the space under the column heading and only messages matching that filter are shown.

### Column Filters Using the Entry Field

You can also type a filter in the blank field and press **Enter**. Upper and lower case letters are treated the same. Separate entries with commas to show messages that match any of them.

While you type, Vehicle Spy may complete the entry with an item from the pulldown list. To keep only what you typed, press **Delete** before you press **Enter**.

**Table 1: Column Filter Entries**

| Entry | What it shows | Example |
| --- | --- | --- |
| Text | Items that contain the text. | **eng** in the Description column shows every message with "eng" in its description or in one of its signal names. |
| Number | In number columns such as ArbId/Header, only the exact value. | **110** shows ID 110, but not 1101. **11** does not show either of them. |
| Range | In number columns, every value from the first number to the last. | **100-1FF** shows IDs 100 to 1FF. |
| **\*** and **?** | **\*** stands for any number of characters, and **?** stands for one character. | **\*6\*** shows every ID that includes a 6, such as 640, 126, and 260. **1??** shows all three digit IDs that begin with 1. |
| **!** at the start | Everything except the items that match. | **!110, 123** hides IDs 110 and 123. |
| **~** before an item | Only items that match the text exactly, including upper and lower case. | **~MS CAN $110** in the Description column shows only messages with exactly that description. |
| **=** at the start | Messages for which an expression is true. Use **x** for the value in the column. | **=x > 0x110** in the ArbId/Header column shows IDs above 110 hexadecimal. |

Type numbers the way they are shown in the column. For example, type IDs in hexadecimal when Hex Format is selected as the [data byte format](messages-view-bottom-toolbar/messages-view-data-byte-format.md). If you change the format, enter the number filters again.

Numbers in an expression that starts with **=** are decimal. Put **0x** in front of a hexadecimal number.

Vehicle Spy shows 29 bit CAN IDs with an **x** in front. Type the x too, for example **x18FEF100**. Ranges and expressions work only for 11 bit IDs.

The Description, DataBytes, Network, and Node columns always treat an entry as text. When ASCII Format or a Unicode format is selected, all columns do.

### Applying, Deleting, and Disabling Column Filters

Entering a column filter also turns the **Filter** button on.

To delete a column filter, click and highlight it, then press the **Delete** key and **Enter** key to confirm.

To disable all column filters without changing them, use the **Filter** button above the [Filter Bar](messages-view-filter-bar/). The Filter text and the column filters fade to gray when they are disabled.
