# Save the Buffer

Save the [Messages view](../) buffer by pressing the **Save** button in the [top toolbar](./) (Figure 1). Tapping [predefined function key](../../../../shared-features-in-vehicle-spy/shared-features-predefined-function-keys.md) **F3 then S** will also work.

![Figure 1: Save the Messages view buffer by clicking Save.](../../../../.gitbook/assets/spysavebuffer.gif)

When the **Save** button is pressed, the **Save Messages** dialog opens (Figure 2). If Messages view is paused, the paused buffer is saved.

![Figure 2: Click the Save button on Messages view to see these options.](../../../../.gitbook/assets/spysavebuffer2.gif)

Choose where to save the file and what to call it:

* **Folder** - The folder the file is saved in. It starts as your [Data Directory](../../../../basic-operation-of-vehicle-spy/data-directory.md). Click **Browse...** to pick another folder. Vehicle Spy remembers the folder you pick for the next save. To go back to the Data Directory, click **Restore default data directory**.
* **File name** - The default name is **Bus Traffic**. The correct file extension is added for you.
* **File type** - The file format. See **Table 1**. Vehicle Spy remembers the last type you saved.

Then set the options you need:

* **Append date & time** - Adds the current date and time to the end of the file name. Keep this option on to avoid replacing an earlier file. Vehicle Spy does not ask before it replaces an existing .VSB, .VSEB, or .ZIP file.
* **Save signals** - Includes decoded signal values in the file. The file is larger, but a database is not needed later to decode it. This option is only available for .CSV files.
* **Save as zip** - Saves a compressed .ZIP file that contains the buffer file. This option has no effect for .MDF files. Do not use it together with **Encryption**.
* **Comments** - A text note that is stored in the file. A note can remind you later where the data came from or why it was saved. Comments are only available for .CSV files.
* **Encryption** - Protects the file with a password. Type the same password in **Password** and **Confirm password**. The file is then saved as an encrypted .VSEB file. Leave both fields empty to save a normal .VSB file. Encryption is only available for the Vehicle Spy Binary file type.

When finished, click **OK** to save the buffer. For .ASC and .BLF files, the **Network Fix Up** dialog then opens. Match each Vehicle Spy network to a Vector network number and click **OK**.

\*Note: Press the **Enter** key as soon as the **Save Messages** dialog appears to quickly save the buffer.

**Table 1: File Types**

| File Type | Description |
| --- | --- |
| Vehicle Spy Capture (\*.CSV) | Comma Separated Value text file that many applications can read. It can include signal data and comments. Ethernet messages are not saved. |
| Vehicle Spy Binary (\*.VSB; \*.VSEB) | Vehicle Spy's own format. Files are smaller than .CSV files, so it is useful for very large buffers. It does not include signal data or comments. A .VSEB file is encrypted with a password. |
| Vector Bus Capture (\*.ASC) | Vector text log file. |
| Vector Binary (\*.BLF) | Vector binary log file. |
| Wireshark/tcpdump PCAP (\*.PCAP) | Packet capture file for Wireshark and similar tools. Only Ethernet messages are saved. |
| Wireshark/tcpdump PCAPNG (\*.PCAPNG) | Newer packet capture format for Wireshark and similar tools. Only CAN, CAN FD, and Ethernet messages are saved. |
| MDF File (\*.mdf) | Measurement Data Format file. |

A buffer saved in Vehicle Spy can be [analyzed](../../../main-menu-measurement/data-analysis/), [reviewed](../../../main-menu-file/review-buffer.md), used as a [simulation file](../../../../basic-operation-of-vehicle-spy/running-and-stopping.md), [played back](../../../../vehicle-spy-tutorials/tutorial-1-basics-of-vehicle-spy/) onto physical networks, or converted to other formats.
