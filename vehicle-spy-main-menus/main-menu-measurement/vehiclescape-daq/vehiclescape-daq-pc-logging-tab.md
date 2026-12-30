# VehicleScape DAQ: PC Logging Tab

PC Logging in [VehicleScape DAQ](./) needs Vehicle Spy Professional or higher. It is very similar to the [Logging](../logging.md) feature for collecting signals while connected to ICS hardware. One difference is that PC Logging provides control over the signal polling rates by using the [Channels Tab](vehiclescape-daq-channels-tab.md) or [Online Tab](vehiclescape-daq-online-tab.md). Another is that PC Logging can be controlled with a [Function Block](../../main-menu-scripting-and-automation/function-blocks/) script.

The PC Logging Tab (Figure 1) determines log file parameters, when to start and stop logging, and how to handle invalid signals. The interface is almost identical to that of the [Logging](../logging.md) view, with a few exceptions:

* **Signals:** There is no signal group to select. PC Logging always logs the signals selected on the [Channels Tab](vehiclescape-daq-channels-tab.md).
* **Start Manually:** This is the default setting (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)). Logging starts when you click **Log** or press **F2** on the [Online Tab](vehiclescape-daq-online-tab.md), or when a function block script runs a [DAQ Action](../../main-menu-scripting-and-automation/function-blocks/function-blocks-types/script-type-function-block-commands/script-type-function-block-command-daq-action.md) command.
* **Trigger when expression is true / Trigger when expression changes:** Logging starts when the expression becomes true, or when its value changes (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)).
* **Start and stop sounds:** Click the speaker button in the **Start Logging** or **Stop Logging** area (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)) to choose a WAV file that plays when logging starts or stops.
* **Comments:** Use this box for your own notes (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFour.gif)).

![Figure 1: The VehicleScape DAQ PC Logging tab.](../../../.gitbook/assets/spypclogging.gif)
