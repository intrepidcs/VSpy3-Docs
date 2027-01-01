# Script Type Function Block Command: Diag Job Action

### Command Description

The **Diag Job Action** command allows a function block script to control diagnostic jobs created in the [Diagnostics](../../../../main-menu-spy-networks/diagnostics/diagnostics-view.md) feature of Vehicle Spy.

### Value Field Parameters

Double-click in the **Value** field to bring up a dialog box to set command parameters (Figure 1). There are two parameters to select: the action to take and the diagnostic job to work with.

![Figure 1: Parameter dialog box for the Diag Job Action function block script command.](../../../../../.gitbook/assets/spyFBCmdDJA.gif)

### Action

Specifies the action that the script should take:

* **Start:** Start the selected diagnostic job if it is not running.
* **Wait Until Complete:** Pause the function block at this step until the diagnostic job is finished.
* **Save:** Save the results of the diagnostic job to a **.csv** file in the [data directory](../../../../../basic-operation-of-vehicle-spy/data-directory.md). The file name is the name of the job followed by the date and time.
* **Stop:** Stop the selected diagnostic job if it is currently running.
* **Call:** Start the diagnostic job and then wait until it is finished. (This combines the **Start** and **Wait Until Complete** actions.)
* **Close TCP Connection:** Close the TCP connection that the diagnostic job uses. This applies to jobs that run over [DoIP](../../../../main-menu-spy-networks/diagnostics-over-ip-doip.md).

### Diag Job

Allows you to select the diagnostic job that this command should act upon. The diagnostic jobs in the current Vehicle Spy setup will be listed in the white box (Figure 1); simply click on the one you want and then press the **OK** button.\
\
The **Find** box allows you to more easily locate the right job in large setups. Type a string in the box to filter the list of diagnostic jobs shown in the selection box, so that only those that match the entered string appear. Press **Clear** to resume showing all diagnostic jobs again.

### DoIP Jobs for CoreMini

The list also shows six jobs that Vehicle Spy adds to the setup: **DOIP\_RESET**, **DOIP\_NUMENTRIES**, **DOIP\_GETIPADDRESS**, **DOIP\_GETVIN**, **DOIP\_GETMACADDRESS** and **DOIP\_GETEDGENODE**. They are for scripts that run in a [CoreMini](../../../../main-menu-tools/utilities-coremini-console/), and they are the only diagnostic jobs that a CoreMini supports.

Most of these jobs work with [application signals](../../../application-signals/). When you select a job, the dialog box shows the signals it needs:

* **DOIP\_NUMENTRIES** and **DOIP\_GETEDGENODE** need an output application signal.
* **DOIP\_GETIPADDRESS**, **DOIP\_GETVIN** and **DOIP\_GETMACADDRESS** need an output and an input application signal.
* **DOIP\_RESET** needs no signal.

Select every signal that is shown. If one is missing, the function block shows an error.

### Example

The script in Figure 2 runs a diagnostic job once. The **Call** action waits until the job is finished, so the results are complete when step 2 saves them.

![Figure 2: Example script that runs a diagnostic job and saves its results.](../../../../../.gitbook/assets/fb_diag_job_action_example.png)
