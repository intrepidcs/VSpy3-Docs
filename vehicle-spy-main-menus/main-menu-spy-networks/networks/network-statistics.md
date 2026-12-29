# Network Statistics

Statistics for a network can be seen in the [Networks](./) view by selecting the **Statistics** button (Figure 1). A description of each statistic is listed below in Table 1. All statistics are cleared each time Vehicle Spy goes online. To clear them yourself, select a network, right click it, and select **Clear Stats**. Select **Clear All Stats** to clear every network.

Turn on **Hide unused networks** (crossed-out eye button) to hide the networks that are not in use. Turn on **Available networks** (plug button) to show only the networks that the connected hardware supports. See [Setup a Network](setup-a-network.md).

![Figure 1: The Networks view statistics mode shows statistics of each network.](../../../.gitbook/assets/spynetstats.gif)

| Network Statistic | Description                                                                                                                                             |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Count             | Count of all messages for a network.                                                                                                                    |
| Tx Count          | Count of all messages transmitted by Vehicle Spy since it went online or since the statistics were cleared.                                             |
| Err Count         | Count of all network errors on the Vehicle network.                                                                                                     |
| Rate (msg/s)      | Current number of messages per second.                                                                                                                  |
| % Use             | The current amount of network bandwidth being used, from 0 to 100 percent. If this shows **Baudrate?**, enter a baud rate for the network.              |
| CAN Tx Errors     | The value of the CAN transmit error counter reported by the hardware.                                                                                   |
| CAN Rx Errors     | The value of the CAN receive error counter reported by the hardware.                                                                                    |
| Max Rate          | Maximum number of messages per second since Vehicle Spy went online or since the statistics were cleared.                                               |
| Max % Use         | Maximum amount of network bandwidth used since Vehicle Spy went online or since the statistics were cleared.                                            |
| Err Rate          | The number of errors per second.                                                                                                                        |
| Tx Rate           | The number of transmitted messages per second.                                                                                                          |
