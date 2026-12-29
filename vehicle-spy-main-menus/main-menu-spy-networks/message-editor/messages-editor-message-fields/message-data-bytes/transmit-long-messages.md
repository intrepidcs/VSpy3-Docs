# Transmit Long Messages

Some protocols, like Keyword 2000, ISO15765-2, and J1939, may require you to enter messages that are much longer than what is available in the Messages Editor spreadsheet. To enter a longer message:

1. Go to the Messages Editor Transmit table and double click on the data byte where the extra bytes start.
2. Click the **...** button next to the data byte (Figure 1). This will open the Extra Bytes dialog (Figure 2). On CAN networks, you can also double click the **More Data** cell to add bytes from B8 on.
3. Enter the bytes in hexadecimal, and then click **OK**.

![Figure 1: The "..." button opens the Extra Bytes dialog.](../../../../../.gitbook/assets/spyLongMsgSelect.gif)

From this dialog, you can enter up to 65000 bytes. The first cell is the data byte that you double clicked. The row and column numbers count from 0, so row 2X, column 5 is 25 bytes after the first cell.

The buttons help you enter many bytes at once. **Fill...**, **Paste**, and **Import...** start at the selected cell.

* **Clear** - removes all of the bytes.
* **Fill...** - fills in a number of bytes from a start value. Each byte changes by the **Step** value. Enter 0 to repeat the start value.
* **Paste** - pastes hexadecimal bytes from the clipboard, with or without spaces between them.
* **Copy** - copies all of the bytes to the clipboard.
* **Import...** - reads bytes from a text file. The file contains decimal values from 0 to 255, separated by commas.

![Figure 2: The Extra Bytes dialog allows you to enter extra bytes to transmit.](../../../../../.gitbook/assets/spyTxLong.gif)
