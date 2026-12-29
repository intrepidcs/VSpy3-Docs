# DPS Archive Viewer

Use [Embedded Tools](./) -> DPS Archive Viewer to look inside a DPS archive file. A DPS archive is a .zip file with the files and steps that are used to program a General Motors ECU. **General Motors** must be on in the Tools -> Options, [Spy Networks tab](../main-menu-tools/tools-options/options-spy-networks-tab/) to see this selection.

![Figure 1: The DPS Archive Viewer.](../../.gitbook/assets/DPSArchiveViewer.gif)

### Open an Archive

Click **Open...** and select a DPS archive (.zip) file. The left side of the view lists the files in the archive with their description and size, and shows a summary. The first file is the utility file. Expand it to see its parts.

The viewer only shows the archive. It does not change it, and does not program an ECU. To flash an ECU, use [ECU Flash Manager](ecu-flashing-documentation/6.-ecu-flash-manager-view.md).

### View the Contents

* **Script** tab - shows the programming steps in order, with the command, arguments, and goto field of each step.
* **Binary File** tab - shows the bytes of a file in hexadecimal and ASCII. Double-click a file in the list on the left to see it here.
* **Project Options** tab - shows the address settings and the number of bytes per message from the archive.

### Reparse and Export

* **Reparse** - reads the archive again, for example after the file has changed.
* **Export...** - saves the summary, the file list, and the script steps as a .csv file.
