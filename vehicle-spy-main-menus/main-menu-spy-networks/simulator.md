# Simulator

### Overview

The **Simulator** is designed to quickly simulate message traffic on a network. The simulator is easy to use, but is flexible enough for very complex simulations. The flexibility allows a user to generate complete interactive simulations with a handful of mouse clicks. To open it, choose [**Spy Networks**](./) **> Simulator**. It needs a Professional license or higher.\
\
The information required to setup the simulator is retrieved from the configured database. This database lists the ECUs involved in a particular network, the messages they transmit and signals present. If the configured database is a GMLAN UEF database, more information is available such as virtual networks involved, periodic message rates, and the ability to simulate receive messages for the selected ECUs.\
\
The simulated messages and signals can be sourced from the simulator or through the normal Vehicle Spy software transmit functions. Signal data can be entered automatically from static values, calculated functions, Vehicle Spy expressions, and saved replay files (Figure 1). Vehicle Spy features such as Graphical Panels and Function Blocks can provide the simulation with further options.

![Figure 1: There are many potential sources of signal data.](../../.gitbook/assets/icsecusim1.gif)

### Creating a Simulation

There are three main steps for creating a simulation (Figure 2).

![Figure 2: Three step process for creating a simulation.](../../.gitbook/assets/icsecusim2.gif)

### 1. [Setup A UEF Database](../main-menu-setup/network-databases.md)

### 2. Select Simulation ECUs:

The first tab in the simulator dialog, **Basic Simulation Setup,** allows selection of what messages and ECUs to simulate. First, choose which messages to send (Figure 3: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)):

* **Simulate transmit messages for selected ECUs** - sends the messages that the selected ECUs transmit. This works with any database type that lists the ECUs.
* **Simulate receive messages for selected ECUs** - sends the messages that the selected ECUs receive.

Changing this choice clears the changes you made to messages and signals.

Next, select the ECUs. You can select one or more ECUs for any networks you are simulating (Figure 3: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)). To quickly select all or unselect all ECUs click **Select All** or **Select None** (Figure 3: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)).

![Figure 3: Select simulation ECUs on the Basic Simulation Setup tab.](../../.gitbook/assets/icsesusim3.gif)

### 3. Modify the Simulation Messages and Signals:

After the ECUs are selected, the simulator will generate a list of messages and signals required for the simulation. The second tab in the simulator, **Simulation Data**, allows setup of the messages and signals used for the simulation (Figure 4).\
\
There are three ways to setup simulation data:

* **Expression** - select one or more signals and click **Apply Expression** (Figure 4: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)). An expression can be a static value, a Vehicle Spy expression, or a signal generator function. Click **Clear Expression** to remove it.
* **Message bytes** - click the **Setup** link next to a message (Figure 4: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)) to [enter default hex bytes](simulator.md#setup-message-options) for the entire message.
* **Log file** - click **Browse...** (Figure 4: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFive.gif)) to use signal data from a file.

If a signal has more than one of these, the expression is used first, then the log file, and then the message bytes. Clear all of your setup for both messages and signals by clicking the **Clear All Customizations** button (Figure 4: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFour.gif)).\
\
For each signal, the list shows the type (**Periodic** if the database has a rate for its message), the rate, the source of its value, the data type, and the min and max value where appropriate. The source is the expression, the data file, or the default value.\
\
Some messages appear in the list with a red line and circle **NO symbol** (Figure 4: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)). This indicates that the message is disabled. If **General Motors** is turned on in the [Spy Networks options](../main-menu-tools/tools-options/options-spy-networks-tab/), the simulator always disables GMLAN diagnostic messages. A user can manually disable any message in the [message setup](simulator.md#setup-message-options).\
\
The simulation log file allows injection of signal values into a simulation. This Excel .CSV file has columns for time and signal value. The time is in seconds, in the **Time (abs)** column. When the time for each row is met the simulator will assign the values in the rows to the signals in the simulation. Turn on **Repeat file when finished** to start the file again when it ends. To quickly generate a template file for use in Excel click the **Generate Template File...** button (Figure 4: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smSix.gif)). This template will create a blank file with a header line with all of the signals used in the simulation. The log file created is compatible with the files saved in the Vehicle Spy logging and bus files that are converted.

![Figure 4: Access message and signal properties from the Simulation Data tab.](../../.gitbook/assets/icsecusim4.gif)

Next, apply a custom expression to each signal in the simulation. Select one or more signals and click **Apply Expression**, or double click a signal. The **Setup Calculated Signal** dialog appears (Figure 5). In this dialog setup the expression for the selected signals.\
\
The calculation type selection allows you to select one of the nine expression types (Figure 5: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)). These expression types include: 1) Random, 2) Sinusoidal, 3) Ramp, 4) Triangle, 5) Square, 6) Custom List, 7) Equation 8) Static Value and 9) Remote Signal. The static value allows the user to enter a value that does not change. The Equation type allows the user to create a Vehicle Spy expression that can include data from other parts of Vehicle Spy. All of the other types are signal generator types. All parts of the signal generator can be controlled by an expression. The example waveform is shown in the right hand graph (Figure 5: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)).

![Figure 5: Applying an expression to a signal with the Setup Calculated Signal dialog.](../../.gitbook/assets/iceecusim5.gif)

### Setup Message Options

Click the **Setup** link next to a message in the **Simulation Data** tab to open the **Custom Message Setup** dialog (Figure 6). It has these options:

* **Disable this Message** (Figure 6: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)) - the simulator does not send the message. This allows another part of Vehicle Spy to send it.
* **Override periodic rate** (Figure 6: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)) - sends the message at the rate you enter instead of the rate from the database. If the database has no rate for the message, enter one here or the message will not be sent.
* **Default Message Bytes (Hex)** (Figure 6: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)) - the bytes of the message before the signals from an expression or file are applied. For FlexRay messages, click **Enter Bytes**.
* **Use J1939 "don't care" overrides** (Figure 6: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFour.gif)) - uses the priority, destination, and source that you enter. This is not available for FlexRay messages.

![Figure 6: Adjust message properties using the Custom Message Setup dialog.](../../.gitbook/assets/iceecusim7.gif)

### Other Simulation Options

The simulator has a few settings that can be accessed from the options tab (Figure 7). Turn off **Automatically start when Vehicle Spy starts** to stop the simulator from starting when Vehicle Spy goes online (Figure 7: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)). This is useful when [automating the simulator](simulator.md#autosim) from a script and you do not want the simulator to start until some initial conditions have been setup.\
\
The next group of settings has to do with network management for single wire CAN simulations. It appears only if **General Motors** is turned on in the [Spy Networks options](../main-menu-tools/tools-options/options-spy-networks-tab/). First, generate a high voltage wake up when the simulation starts (Figure 7: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)). Second, you can have the simulator send out a VNMF message every three seconds with a specified ID (Figure 7: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)). This VNMF message will activate all VNs except for the diagnostics VN.\
\
**Note**: It is possible the VNMF message the simulator sends out is not the most appropriate for your simulation. In these cases you can disable the simulator's VNMF and generate your own using Vehicle Spy [function block scripts](../main-menu-scripting-and-automation/function-blocks/function-blocks-types/script-type-function-block.md).

![Figure 7: Use the Options tab to change when the simulator starts and Network Management parameters.](../../.gitbook/assets/iceecusim6.gif)

### Automating the Simulator <a href="#autosim" id="autosim"></a>

The simulator can be fully automated via the Text API which is accessible through Function Blocks and external applications. Automatically setup, start, and stop the simulator as tests require.
