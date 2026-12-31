# Message Capture Method: Start Options

In [VehicleScape DAQ](../../../) [Standalone Logging](../../), the second set of options for the [Message Capture](./) method allows you to choose start options for the collection. There are four main options here, and which selection is made alters other options both in this area and the [Stop](../message-capture-method-stop-options/) section.

Table 1 contains a summary of the start options and information about how each affects other Standalone Logging settings. Subsections following the table describe each of the options, as well as the **Always DAQ** option.

**Table 1: Collection Start Options for the Messages Method**

| Start Option                                                              | Description                                                | Impact on Collection Start Settings                                                                                                                                                                                                                                                                                                                                                                                                                  | Enabled Collection Configuration Settings                                                                                                                                                                                                                                                                                                                                                       |
| ------------------------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Start immediately**                                                     | Start logging data immediately after power up.             | Most other settings are disabled.                                                                                                                                                                                                                                                                                                                                                                                                                    | <p><a href="../message-capture-method-stop-options/message-capture-method-stop-options-finish-after-collecting-messages-or-when-expression-is-true.md">Finish after collecting # messages</a>,<br><a href="../message-capture-method-stop-options/message-capture-method-stop-options-finish-after-collecting-messages-or-when-expression-is-true.md">Finish after # seconds</a>,<br><a href="../message-capture-method-stop-options/message-capture-method-stop-options-finish-after-collecting-messages-or-when-expression-is-true.md">or Finish when expression is true</a>.</p> |
| <p><strong>Start when</strong><br><strong>expression becomes true</strong></p> | Start logging data after the specified expression is true. | Enables the ![](../../../../../../.gitbook/assets/fxbutton.gif) button so an expression can be entered using the [Expression Editor](../../../../../../shared-features-in-vehicle-spy/shared-features-expression-builder.md), as well as extra boxes to enable alternative triggering methods.                                                                                                                              | <p><a href="../message-capture-method-stop-options/message-capture-method-stop-options-finish-after-collecting-messages-or-when-expression-is-true.md">Finish after collecting # messages</a>,<br><a href="../message-capture-method-stop-options/message-capture-method-stop-options-finish-after-collecting-messages-or-when-expression-is-true.md">Finish after # seconds</a>,<br><a href="../message-capture-method-stop-options/message-capture-method-stop-options-finish-after-collecting-messages-or-when-expression-is-true.md">or Finish when expression is true</a>.</p> |
| **Start every # seconds** | Start logging data again each time the entered number of seconds has passed. | The expression and trigger settings are disabled. | **Collect for** # seconds |
| **Start using trigger expression**                                        | Start logging data after an expression action.             | <p>Enables the <img src="../../../../../../.gitbook/assets/fxbutton.gif" alt=""> button so an expression can be entered using the <a href="../../../../../../shared-features-in-vehicle-spy/shared-features-expression-builder.md">Expression Editor</a>, as well as extra boxes to enable alternative triggering methods.<br><br>Also enables extra settings to specify the trigger condition (see below for details).</p> | [Pre/Post Collection](../message-capture-method-stop-options/message-capture-method-stop-options-pre-post-collection.md) or [One-shot Report](../message-capture-method-stop-options/message-capture-method-stop-options-one-shot-report.md).                                                                                                                                                   |

### Start Immediately

Data begins logging as soon as the device powers up. The Start Options subsection appears as shown in Figure 1.

![Figure 1: Start section options with Start immediately Selected.](../../../../../../.gitbook/assets/collection_start_options_immediately.gif)

### Start When Expression Becomes True

Selecting this option allows you to enter an expression that must be true for collection to start. The Start Options subsection will appear as shown in Figure 2.

![Figure 2: Start section options with Start when expression becomes true Selected.](../../../../../../.gitbook/assets/collection_start_options_when_expression_is_true.gif)

Press the ![](../../../../../../.gitbook/assets/fxbutton.gif) button to select an expression that must be true to start collection. You can also check boxes to enable collection to begin on the following events:

* neoVI MIC button press
* Push Button Pendant / MISC 5 Trigger

### Start Every # Seconds

This option starts the collection again each time the entered number of seconds has passed. The **Stop** section then shows only **Collect for**, which sets how many seconds each collection lasts.

### Start Using Trigger Expression

This option provides extra options for how to trigger data collection based on an expression. Enabling it will cause additional settings to be displayed, as shown in Figure 3.

**Note:** The **Start using trigger expression** option is also used by the [Bus Query](../collections-and-methods-bus-query-method.md) method.

![Figure 3: Start section options with Start using trigger expression Selected.](../../../../../../.gitbook/assets/collection_start_options_using_trigger_expression.gif)

### Selecting a Trigger

The ![](../../../../../../.gitbook/assets/fxbutton.gif) button is enabled, along with the additional optional trigger options mentioned above:

* neoVI MIC button press
* Push Button Pendant / MISC 5 Trigger

### Determining a Trigger Event

There are also three options for determining how to use the selected expression:

* **Trigger when expression is true:** Start logging data when the expression is true, optionally for a set period of time.
* **Trigger when expression changes:** Start logging when the expression changes from its current value.
* **Trigger when expression increases / decreases / changes / exceeds constant and then decreases:** Start logging when the selected event occurs.

Turn on **Play Tone for** to have supporting hardware play a tone for the entered number of seconds.

### Always DAQ Option

When enabled, always request DAQ items even if they are not being logged. Requested DAQ items are diagnostic signals that get polled from ECUs like DTCs, PIDs, ISO 14229 IDs, and MEP A2L file data items.

This must be enabled if the Start [expression](../../../../../../shared-features-in-vehicle-spy/shared-features-expression-builder.md) uses any requested DAQ item. It is enabled automatically when a collection uses **Start immediately** with **Restart the collection when finished**, uses [Pre/Post Collection](../message-capture-method-stop-options/message-capture-method-stop-options-pre-post-collection.md) or [Bus Query](../collections-and-methods-bus-query-method.md), or has a start expression that uses a requested DAQ item.
