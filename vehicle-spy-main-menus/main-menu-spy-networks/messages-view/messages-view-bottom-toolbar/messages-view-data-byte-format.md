# Messages View Data Byte Format

Six format buttons are located in the [bottom toolbar](./) of [Messages view](../) (Figure 1). These buttons allow for quick, one-click formatting of the DataBytes, ArbId/Header, J1939 PGN, and some other number [columns](../messages-view-column-headers.md).\
The six buttons pictured below (from left to right) are: Hex Format (**FF**), Decimal Format (**.00**), ASCII Format (**Ab**), Binary Format (**10**), Unicode Big Endian (**BE**), and Unicode Little Endian (**LE**). Hex Format is the default.

![Figure 1: Change the data byte format with a single click!](../../../../.gitbook/assets/spydbytefromat.gif)

The DataBytes column supports all six formats, but other columns have special cases as follows:

* ArbId/Header - will use the hex format if ASCII or either unicode format is selected.
* J1939 PGN - will use the hex format if ASCII or either unicode format is selected.
* J1939 PGN (Converted) - displays hex if the decimal format is selected, and decimal for all other formats.

The selected format also decides how numbers are read when you enter a [column filter](../messages-view-column-filters.md). If you change the format, enter the number filters again.

This format selection does NOT affect the contents of saved buffers. Saved buffers always use the hexadecimal format. The exception is **Save Grid Data** in the [message task menu](../messages-view-buffer-display/messages-view-task-menus.md), which saves the values as they are shown.
