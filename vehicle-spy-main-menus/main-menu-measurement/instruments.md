---
description: Control lab instruments from Vehicle Spy
---

# Instruments

Use the Instruments view to control rack-and-stack instruments, such as power supplies and meters, from Vehicle Spy. You set up each instrument once, and then send it SCPI commands from [Function Blocks](../main-menu-scripting-and-automation/function-blocks/).

To open the view, choose **Measurement > Instruments**. It needs an Enterprise license.

Vehicle Spy can reach an instrument over Ethernet or RS232.

### Connect an Ethernet Instrument

1. Connect the instrument to the PC with an Ethernet cable and switch it on.
2. Find the IP address and port number of the instrument. Its manual explains where to look.
3. In Vehicle Spy, choose **Tools > Options**. On the **Spy Networks** tab, select **Use PC Ethernet interface**, click **OK**, and let Vehicle Spy restart.
4. Choose **Measurement > Instruments** and click the plus button to add an instrument (Figure 1).
5. Enter a name, choose **Ethernet** as the **Interface**, and enter the **Address** and **Port**.
6. On the [Logon screen](../main-menu-file/the-logon-screen.md), select the PC network interface that the instrument is connected to. Then start Vehicle Spy.
7. Choose **Spy Networks > TCP/IP** and check that the connection to the instrument is **ESTABLISHED**.
8. In the Instruments view, click **Test Connection**.

If the connection works, Vehicle Spy shows the identification that the instrument sends back. If the instrument does not answer, it shows a connection error. If Vehicle Spy cannot connect to the address and port, the error is listed in the Problem Log (Figure 2).

<div data-full-width="false"><figure><img src="../../.gitbook/assets/image-000.jpg" alt="Configuring Ethernet Instruments from Vehicle Spy - Connection success"><figcaption><p>Figure 1: Configuring Ethernet Instruments from Vehicle Spy - Connection success</p></figcaption></figure></div>

<figure><img src="../../.gitbook/assets/image-001.jpg" alt="Configuring Ethernet Instruments from Vehicle Spy - Connection Failure"><figcaption><p>Figure 2: Configuring Ethernet Instruments from Vehicle Spy - Connection Failure</p></figcaption></figure>

The [Messages view](../main-menu-spy-networks/messages-view/) shows the commands and responses of Ethernet instruments (Figure 3).

<figure><img src="../../.gitbook/assets/image-002.jpg" alt="Messages View displaying the commands sent to the Instrument"><figcaption><p>Figure 3: Messages View displaying the commands sent to the Instrument</p></figcaption></figure>

### Connect an RS232 Instrument

1. Connect the instrument to the PC, for example with a USB to RS232 converter, and switch it on.
2. In the Windows Device Manager, find the COM port of the instrument. For COM44, the port number is 44.
3. In Vehicle Spy, choose **Measurement > Instruments** and click the plus button to add an instrument (Figure 4).
4. Enter a name, choose **RS232** as the **Interface**, and enter the port number in **Port**.
5. Click **Edit...** in the **Settings** column and match the settings to the instrument. See [Instrument Settings](instruments.md#instrument-settings).
6. Start Vehicle Spy and click **Test Connection**.

If the connection works, Vehicle Spy shows the identification that the instrument sends back. If the instrument does not answer, it shows a connection error (Figure 5).

<div data-full-width="false"><figure><img src="../../.gitbook/assets/image-003.jpg" alt="RS232 Instrument setup - Connection success"><figcaption><p>Figure 4: RS232 Instrument setup - Connection success</p></figcaption></figure></div>

<figure><img src="../../.gitbook/assets/image-004.jpg" alt="Figure 5: RS232 Instrument setup - Connection Failure"><figcaption><p>Figure 5: RS232 Instrument setup - Connection Failure</p></figcaption></figure>

### Instruments View Columns

* **Index:** The key of the instrument. Vehicle Spy fills it in.
* **Instrument Name:** A name for the instrument. The [Instrument Database](instruments.md#instrument-database) uses it to find the commands for this instrument.
* **Interface:** **Ethernet** or **RS232**.
* **Settings:** Click **Edit...** to open the settings for the interface.
* **Address:** The IP address of an Ethernet instrument. RS232 instruments do not use it.
* **Port:** The TCP port number for Ethernet, or the COM port number for RS232.
* **Test:** Click **Test Connection** to ask the instrument for its identification. Vehicle Spy must be running.

### Send Commands from a Function Block

Use the **Instrument Action** command in a script type function block to send commands to an instrument (Figure 6).

<figure><img src="../../.gitbook/assets/image-005.jpg" alt="Instrument Action FB command in Vehicle Spy"><figcaption><p>Figure 6: “Instrument Action” FB command in Vehicle Spy</p></figcaption></figure>

1. Add a step to the script and choose **Instrument Action** as its command.
2. Open the value of the step to show the Setup Instrument Action dialog (Figure 7).
3. Choose the **Instrument Name**. The list shows the instruments from the Instruments view.
4. Choose what to send:
   * **Single Command:** Type the command, or choose one from the Instrument Database.
   * **Multiple Commands:** Click **Read from File...** and choose a text file with one command on each line (Figure 8).
5. For a single command that returns a response, choose an [Application Signal](../main-menu-scripting-and-automation/application-signals/) in **Assign Result to Application Signal (Optional)**. You can then show the result on a Graphical Panel. Leave it blank if the command has no response.
6. Click **OK**.

<figure><img src="../../.gitbook/assets/image-006.jpg" alt="Setup Function Block for Instrument Action"><figcaption><p>Figure 7: Setup Function Block for Instrument Action</p></figcaption></figure>

A command file is useful for longer sequences, such as setting up an instrument or a waveform. You can use the same file in several Vehicle Spy setups.

<figure><img src="../../.gitbook/assets/image-007.jpg" alt="Multiple Commands Usage"><figcaption><p>Figure 8: Multiple Commands Usage</p></figcaption></figure>

### Instrument Database

The Instrument Database holds commands with easy names, so you do not need to type them in each function block step. To open it, click the database button in the Instruments view or in the Setup Instrument Action dialog (Figure 9).

<figure><img src="../../.gitbook/assets/image-008.jpg" alt="Instrument Database"><figcaption><p>Figure 9: Instrument Database</p></figcaption></figure>

Each row is one command:

* **Index:** The number of the entry. Vehicle Spy fills it in.
* **Instrument Type:** For example, Power Supply.
* **Instrument Name:** For example, N7971A. Use the same name as in the Instruments view.
* **Command Name:** The name to show in the command list, for example, Identify.
* **Command String:** The command to send, for example, \*IDN?
* **Command Response:** A note about what the instrument sends back.
* **Application Signal:** The Application Signal that belongs to this command.

Use the buttons at the top to add or remove an entry, open a database, save the database, or start a blank one. **Load default database** opens InstrumentDatabase.xml from your [data directory](../main-menu-file/data-directory.md). You can add your own commands and save the database as an XML file with a different name.

Your setup remembers which database is loaded. If you save the setup as a .vs3zip file, the database is included.

To use a command, open the Setup Instrument Action dialog, choose the instrument, and choose a command name from the **Single Command** list (Figure 10). The step then sends the command string of that entry.

With **Show Commands for the selected Instrument** selected, the list shows only the commands for the chosen instrument. Clear it to see every command in the database.

<figure><img src="../../.gitbook/assets/image-009.jpg" alt="Choosing commands from Instrument Database"><figcaption><p>Figure 10: Choosing commands from Instrument Database</p></figcaption></figure>

### Instrument Settings

Click **Edit...** in the **Settings** column to open these settings.

RS232 instruments (Figure 11):

* **Baud Rate**, **Data Bits**, **Parity**, and **Stop Bits:** Use the same values as on the instrument.
* **Flow Control:** Not supported.
* **Command Termination:** The characters that Vehicle Spy adds to the end of each command. Choose what the instrument expects. The default is \<CR>\<LF>.
* **Response Termination:** Fixed. RS232 responses must end with a line feed (\<LF>).
* **Default Timeout:** How long to wait for a response, from 1 ms to 3000 ms.

<figure><img src="../../.gitbook/assets/image-010.jpg" alt="RS232 Instrument settings"><figcaption><p>Figure 11: RS232 Instrument settings</p></figcaption></figure>

Ethernet instruments have only **Command Termination**, **Response Termination**, and **Default Timeout** (Figure 12).

<figure><img src="../../.gitbook/assets/image-011.jpg" alt="Ethernet Instrument settings"><figcaption><p>Figure 12: Ethernet Instrument settings</p></figcaption></figure>
