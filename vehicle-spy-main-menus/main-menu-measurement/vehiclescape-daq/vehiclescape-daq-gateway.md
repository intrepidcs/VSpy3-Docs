# VehicleScape DAQ: Gateway

The [VehicleScape DAQ](./) Gateway tab allows you to configure either a standard gateway or a logging gateway. Data to be gated is selected on the [Channels tab](vehiclescape-daq-channels-tab.md). Channels longer than 64 bits cannot be gated. VehicleScape DAQ will package the selected data into messages and transmit them on the gateway network.

The generation of the gateway is based on the functionality and setup options defined under [Standalone Logging](vehiclescape-daq-standalone-logging-tab/), which are used to generate the necessary transmit messages and function blocks. The gateway will also generate a DBC file that you can use to decode the transmit messages. The file is saved in your data directory as `<DAQ name>_GatewayDatabase.dbc`. If **Save to local file system** is checked on the Standalone Logging tab, Vehicle Spy asks you where to save it.

The Gateway Tab is divided into two sections, **Periodic Gateway Setup** and **Generate**, as shown in Figure 1.

![Figure 1: The VehicleScape DAQ Gateway Tab.](../../../.gitbook/assets/spyvscapedaqgateway.gif)

### Periodic Gateway Setup

The top half of the tab is where the main gateway parameters are defined:

* **Gateway Network:** Choose the CAN network to which you would like the gateway to transmit messages.
* **ArbID:** The starting ArbID in hex format. If the data needs more than one message, each further message uses the next ArbID. Check **extended (29bit)** to use extended arbitration IDs.
* **Transmit Rate:** The rate, in milliseconds, that the gateway messages should be sent.
* **Setup Gateway for manual control:** Generates the gateway function block with a manual start, so that you decide when the block runs. Start it from another [function block](../../main-menu-scripting-and-automation/function-blocks/), for example.

### Generate

Choose the type of gateway you wish to create:

* **Gateway Logger:** Vehicle Spy will create a gateway logger using all of the logger settings defined under [Standalone Logging](vehiclescape-daq-standalone-logging-tab/).
* **Standard Gateway:** Only a gateway will be defined, without logging functions.

Then use one of these buttons, which are available only while Vehicle Spy is offline:

* **Generate Gateway:** Generates the messages and function blocks for the gateway. The [generation options](vehiclescape-daq-standalone-logging-tab/standalone-logging-generation-options.md) on the Standalone Logging tab set whether the script is made for a CoreMini or for Vehicle Spy.
* **Clean:** Removes the messages, function blocks and application signals that were generated before.
