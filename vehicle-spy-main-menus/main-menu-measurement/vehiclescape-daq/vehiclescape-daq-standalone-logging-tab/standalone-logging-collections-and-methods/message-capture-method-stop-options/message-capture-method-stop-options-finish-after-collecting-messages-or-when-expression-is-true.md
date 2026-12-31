# Message Capture Method: Stop Options: Finish After Collecting Messages or When Expression is True

When using the [Message Capture](../collections-and-methods-message-capture-method/) method for [Standalone Logging](../../) within [VehicleScape DAQ](../../../), selecting **Start immediately** or **Start when expression becomes true** for the [Start Option](../collections-and-methods-message-capture-method/message-capture-method-start-options.md) causes the [Stop Options](./) to consist of three choices, as shown in Figure 1:

* **Finish after collecting # messages:** Stop logging when the specified number of messages has been collected after the [Start](../collections-and-methods-message-capture-method/message-capture-method-start-options.md) trigger.
* **Finish after # seconds:** Stop logging when the specified number of seconds has passed.
* **Finish when expression is true:** Stop logging when the selected expression is true; use the ![](../../../../../../.gitbook/assets/fxbutton.gif) button to build the expression using the [Expression Editor](../../../../../../shared-features-in-vehicle-spy/shared-features-expression-builder.md).

**Finish after collecting # messages** and **Finish when expression is true** can be used together. Logging then stops when the first of the two is reached. **Finish after # seconds** is used by itself.

![Figure 1: The Finish after collecting # messages / Finish after # seconds / Finish when expression is true Stop Options.](../../../../../../.gitbook/assets/spyvssalcollectconfigfinishmsgsexpr.gif)
