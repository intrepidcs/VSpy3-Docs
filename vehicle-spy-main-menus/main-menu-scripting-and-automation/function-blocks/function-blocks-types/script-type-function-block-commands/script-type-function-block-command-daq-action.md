# Script Type Function Block Command: DAQ Action

### Command Description

The **DAQ Action** command allows a script type function block to control the operation of a [VehicleScape DAQ](../../../../main-menu-measurement/vehiclescape-daq/) setup.

### Value Field Parameters

Double-click in the **Value** field for the command to launch a dialog box to set its parameters (Figure 1). There are two to select: the action to take and the DAQ configuration to act upon.

![Figure 1: Parameter dialog box for the DAQ Action function block script command.](../../../../../.gitbook/assets/spyFBDAQAction.gif)

### Action

Specifies what the script should do:

* **Start:** Start the selected DAQ job, and start logging its data.
* **Wait Until Complete:** Pause the function block at this step until the DAQ job is finished.
* **Save:** Start logging the data of the DAQ job to the log file set on its [PC Logging tab](../../../../main-menu-measurement/vehiclescape-daq/vehiclescape-daq-pc-logging-tab.md).
* **Stop:** Stop the DAQ selected if it is currently running.
* **Call:** Start the DAQ job and then wait until it is finished.
* **Save One Shot:** Save one line with the present value of every channel in the DAQ job. Vehicle Spy writes it to a new **.csv** file in the [data directory](../../../../../basic-operation-of-vehicle-spy/data-directory.md). The name of the file ends with **One Shot Log**.

**Wait Until Complete** and **Call** wait until the DAQ job is finished. When that happens depends on the DAQ job:

* If **Single shot diagnostics** is checked on its [Online tab](../../../../main-menu-measurement/vehiclescape-daq/vehiclescape-daq-online-tab.md), the job requests each item once and then finishes on its own.
* If it is not checked, the job runs until something stops it, such as another function block. Until then, the script stays at this step.

### DAQ

Allows you to select the DAQ to which the selected action should be applied. The DAQ jobs in the current Vehicle Spy setup will be listed in the box on the right (Figure 1); simply click the one you want before pressing the **OK** button.\
\
The **Find** box allows you to more easily find the right DAQ in setups where there are many. Type a string in the box to filter the list of DAQ configurations shown in the selection box, so that only those that match appear. Press **Clear** to resume showing all DAQ setups again.

### Example

The script in Figure 2 starts a DAQ job, lets it collect data for 10 seconds, and then stops it.

![Figure 2: Example script that runs a DAQ job for 10 seconds.](../../../../../.gitbook/assets/fb_daq_action_example.png)
