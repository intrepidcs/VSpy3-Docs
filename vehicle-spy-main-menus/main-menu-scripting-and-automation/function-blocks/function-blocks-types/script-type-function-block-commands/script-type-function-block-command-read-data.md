# Script Type Function Block Command: Read Data

### Command Description

The **Read Data** command allows data from a text file to be loaded into one or more application signals within Vehicle Spy.

### Value Field Parameters

The dialog box launched by double-clicking the **Value** field contains three tabs that let you select the file to read from, decide what data to read, and choose where to store it.

### Filename Tab

You will first see the leftmost tab, named **Filename**, which naturally is used to select the file to read data from (Figure 1).

### Dynamic file name / Static file name

You have two options to determine the filename:

* **Dynamic file name:** Select an [application signal](../../../application-signals/) in the setup that contains the name of the file. This allows you to change the name of the file as needed by using other script commands. Dynamic file names are not supported in a [CoreMini](../../../../main-menu-tools/utilities-coremini-console/).
* **Static file name:** Enter a static filename in the adjacent box, or press **...** to select a file. A file in the current user's [data directory](../../../../../basic-operation-of-vehicle-spy/data-directory.md) does not need a path, and a **.txt** file does not need an extension.

Figure 1 shows the filename dynamically selected from the **Read Data Filename** application signal.

### Fast access for CoreMini

This setting is for scripts that run in a CoreMini. When it is checked, the device keeps the data in its internal memory instead of reading it from the SD card. The data is stored in Flash if the CoreMini **Optimization Level** is **On - Use Flash**, or in RAM if not.

![Figure 1: Read Data command parameters - Filename Tab](../../../../../.gitbook/assets/fb_read_data_1.gif)

### File Line To Read Tab

Here you specify which line of the file you want to read, using an expression built with the [Expression Builder](../../../../../shared-features-in-vehicle-spy/shared-features-expression-builder.md). In Figure 2, we are choosing the line number based on the value of the **Data Line** application signal. You can also enter a static line number within the Expression Builder if you prefer. The first line of the file is line 1.

![Figure 2: Read Data command parameters - File Line To Read Tab](../../../../../.gitbook/assets/fb_read_data_2.gif)



### Storage Signal Tab

In this tab you select one or more application signals into which to store the data that is read from the file.

The line of data is split at its commas, and each element is assigned in order to the application signals in the list. If the list has only one signal, it receives the first element, which is the whole line when the line has no commas. Figure 3 shows three application signals assigned to a **Read Data** command.

A text application signal receives the element as text. Any other application signal receives it as a number. To write a hexadecimal number in the file, start it with **0x**, **$** or **&h**.

There are several buttons here for managing the application signal list, which are mostly self-explanatory:

* **Add >>:** Adds the selected application signal to the list.
* **Up and down arrows:** Move the selected application signal within the list so you can reorder the signals.
* **Remove:** Deletes the selected application signal from the list.
* **Clear:** Removes all signals from the list.

If the list has more signals than the line has elements, Vehicle Spy adds a warning to the Problem Log, and the remaining signals do not change. To turn off this warning, check **Disable warnings about mismatched lengths**.

![Figure 3: Read Data command parameters - Storage Signal Tab](../../../../../.gitbook/assets/fb_read_data_3.gif)

### Using the Command in a CoreMini

* The file is copied into the CoreMini when you compile it. If you change the file, compile the CoreMini again.
* All elements are read as numbers.
* **Read Data Step : Max Values Per File Line** on the CoreMini [Advanced Settings](../../../../main-menu-tools/utilities-coremini-console/utilities-coremini-advanced-settings.md) tab limits how many signals the command can fill.

### Example

The script in Figure 4 reads the first 10 lines of a file, one line at a time. Step 3 stores three values from the line in three application signals. Steps 4 and 5 then go to the next line and repeat the command. To use the values of each line, add your commands after step 3.

![Figure 4: Example script that reads a file line by line.](../../../../../.gitbook/assets/fb_read_data_example.png)
