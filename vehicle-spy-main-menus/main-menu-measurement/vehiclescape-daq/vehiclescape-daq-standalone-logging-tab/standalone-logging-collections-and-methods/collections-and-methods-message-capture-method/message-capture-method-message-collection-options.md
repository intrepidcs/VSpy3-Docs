# Message Capture Method: Message Collection Options

In [VehicleScape DAQ](../../../) [Standalone Logging](../../), the first set of options for the [Message Capture Method](./) deals with which messages to collect. Figure 1 shows this subsection of the options tab.

![Figure 1: Message Collection Options for the VehicleScape DAQ Standalone Logging Message Capture collection method.](../../../../../../.gitbook/assets/spyvssalmsgcollectoptions.gif)

There are two main options:

* **Log all bus messages (on All or Specific Networks):** Log all messages from all networks. Click **Select Networks** to log only the networks you choose.
* **Log only the items selected on the Channels tab:** Log only data selected on the [Channels tab](../../../vehiclescape-daq-channels-tab.md).

Three check boxes leave out messages from the collection:

* **Exclude Slave A** and **Exclude Slave B:** Do not log the messages from the networks of slave A or slave B.
* **Exclude Ethernet 03:** Do not log the messages from Ethernet 03.

### Advanced Collection Options

Clicking the **Log only the items selected on the Channels tab** option enables the **Advanced Options** button, which when clicked, opens up a dialog box with more specific settings, as shown in Figure 2.

![Figure 2: Advanced Message Collection Options when collecting from selected channels.](../../../../../../.gitbook/assets/spyvssalmsgcollectadvancedoptions.gif)
