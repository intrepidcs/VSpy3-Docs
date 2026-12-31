# Utilities: VS3EXE Generator

The VS3EXE Generator (Figure 1) converts a Vehicle Spy setup into a simplified version that others can use but not change. This makes your setup easier to use and helps prevent mistakes. The new file has the extension .vs3exe. It is not a program. It opens in Vehicle Spy, so the person who uses it needs Vehicle Spy with a Professional or higher license, or a license that runs only vs3exe files.

A Professional or higher license is needed to generate a vs3exe file.

![Figure 1: The VS3EXE Generator.](../../../.gitbook/assets/spyVS3EXEGenerator.gif)

### Generate a VS3EXE File

1. Open the setup that you want to convert.
2. Select [Embedded Tools](../../main-menu-embedded-tools/) -> VS3EXE Generator.
3. In **Executable Name**, enter the name to show in the title bar. In **Icon Location**, you can select an icon (.ico) file to show while the file is open.
4. Select the options that you want.
5. Click **Generate VS3EXE**, and then select a name and folder for the file. The area at the bottom shows **Finished!** when the file is ready.

### Options

* **Auto Start** - goes online as soon as the file is opened. If no hardware is found, the user is asked whether to use simulation mode. Off by default.
* **Display Widgets** - shows the widgets at the bottom of the window. On by default.
* **Display Graphical Tabs Panel** - shows the tabs that are used to change between graphical panels. On by default.
* **Block external Text API connections** - prevents other programs from controlling Vehicle Spy with the [Text API](../../../vehicle-network-interface-hardware/vehicle-spy-text-api/) while the file is open. Off by default.
* **Allow Run Types** - sets which selections are in the list next to the button that starts Vehicle Spy: Run with Transmit, Run Monitor Only, Run With MEP, Run Simulation, and Run Analysis. All are on by default.
* **Graphical Panel (include in EXE)** - lists each graphical panel in the setup, such as **Panel 1**. Select the check box to the left of the name to include that panel in the file. All are included by default.
* **Hidden at start** - select the check box on the right, in the same row, to hide that panel when the file is opened. It is available only for a panel that is included. Off by default.

Use the **All** and **None** buttons to select or clear every check box in a column.

### Use a VS3EXE File

Double-click the file in Windows Explorer to open it. Vehicle Spy opens without its menus, and the setup cannot be saved (Figure 2). It shows only these views, if they were open when the file was generated:

* Messages
* Signal Plot
* Signal List
* Graphical Panels (locked)
* MEP value, curve, and map editors
* Snapshot
* ECU Flash Designer and ECU Flash Manager

Other views are hidden. The setup in Figure 2 also has a Function Blocks view, which is not shown.

![Figure 2: A vs3exe file with one graphical panel. The title bar shows the Executable Name.](../../../.gitbook/assets/vs3exe-open.png)
