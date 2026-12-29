# TCP/IP

The **TCP/IP** view sets up the network interfaces that Vehicle Spy uses for TCP/IP and shows the status of its connections. A valid TCP/IP connection is required for [Diagnostics over IP (DoIP)](diagnostics-over-ip-doip.md). A maximum of 128 TCP connections are allowed. TCP/IP view is opened from the [Spy Networks](./) menu. It needs a Professional license or higher.

Ethernet communication involves many protocols and TCP/IP view supports the following:

**Table 1: Ethernet Protocols Supported in VSpy's TCP/IP**

| Acronym | Name                                | Description                                                    |
| ------- | ----------------------------------- | -------------------------------------------------------------- |
| TCP     | Transmission Control Protocol       | Controls data flow between two nodes.                          |
| IP      | Internet Protocol                   | Controls addressing to ensure data gets to the correct node.   |
| UDP     | User Datagram Protocol              | Sends data between nodes without a connection.                 |
| IGMP    | Internet Group Management Protocol  | Supports data flow from one node to nodes in a specific group. |
| AutoIP  | Automatic Private IP Addressing     | Link-local IP address configuration per RFC 3927.              |
| DHCP    | Dynamic Host Configuration Protocol | Dynamic IP address distribution per RFC 2132.                  |
| ARP     | Address Resolution Protocol         | Maps virtual IP addresses to physical MAC addresses.           |

### TCP in Vehicle Spy

TCP has a virtual [network](networks/) in Vehicle Spy to expose data hidden within the raw ethernet traffic found on the physical networks like "Ethernet" and "OP (BR) ETH01". TCP also has a predefined [column set](messages-view/messages-view-column-headers.md) on [Messages](messages-view/) view to quickly organize the data from the virtual networks.

To use the Ethernet port of your computer, turn on **Use PC Ethernet interface** in Tools > Options > [Spy Networks tab](../main-menu-tools/tools-options/options-spy-networks-tab/). Then select the port on the logon screen.

![Figure 1: Use TCP/IP view to setup a MAC and IP address for Vehicle Spy and see the status of its TCP/IP connections.](../../.gitbook/assets/TCPIP.gif)

### Interfaces

Each tab is one interface, with its own addresses and settings. Click the plus button to add an interface. Click the **x** on a tab to remove one. There is always at least one interface.

Set up the interfaces while Vehicle Spy is offline. The settings are saved in the setup file.

* **Vehicle Spy Network** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFive.gif)) - the Ethernet network that this interface uses.
* **VLAN** - click the button to add a VLAN tag to the interface. Only a single VLAN tag is supported.

### MAC Address

The **MAC Address** (Media Access Control) (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)) is a static address associated with a physical ethernet device. Vehicle Spy displays the address as a series of six bytes in hexadecimal format. The first three bytes of the MAC Address are 00:FC:70 for ICS hardware.

* Inherit from device - use the MAC address of ICS hardware that is [online](../../basic-operation-of-vehicle-spy/running-and-stopping.md) with VSpy. If the network uses the Ethernet port of your computer, this is the MAC address of that port.
* Manually assigned - use the MAC address entered.

### IPv4 Address

Turn on **Enabled** in the **IPv4** area to use IPv4. The **IPv4 Address** (Internet Protocol) (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)) is a dynamic address associated with a virtual node which is assigned as needed to route ethernet traffic correctly. Vehicle Spy displays the address as a series of four bytes in decimal format. A typical address to use is in the range from 192.168.000.000 to 192.168.255.255 which is reserved for private networks.

* Inherit from OS - use the IP address, subnet mask, and gateway of the computer Ethernet port that is selected on the logon screen.
* Manually assigned - use the IP address entered.
* AutoIP + DHCP - use an IP address that configures itself after VSpy goes online with hardware.

The **Subnet Mask** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)) defines a network ID and host ID within the IP Address. The mask is logically AND'ed with the IP address to determine the IDs. Binary ones in the mask indicate the network ID and binary zeroes indicate the host ID. Vehicle Spy displays the mask as a series of four bytes in decimal format. A typical mask to use is 255.255.255.000.

The **Gateway Address** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFour.gif)) is the address of a router connected to other networks. This is where data will go if it has an unknown destination. Vehicle Spy displays the address as a series of four bytes in decimal format.

If **Send gratuitous ARP announce** is enabled then Vehicle Spy will announce its MAC and IP addresses after going online with hardware.

If **Report IGMP group memberships** is enabled then Vehicle Spy will broadcast its group memberships after going online with hardware. IGMP supports data flow from one node to nodes in a specific group.

### DHCP Server

Turn on **Enable DHCP Server** to let Vehicle Spy give IP addresses to other nodes on the network. A table of the active leases then appears at the bottom of the view.

Click **DHCP Server Settings** to change the address range, gateway, DNS servers, and lease time. Turn off **Use stack settings** to enter your own subnet mask, address range, and gateway. To always give the same address to a node, add its MAC address and IP address to the table in this dialog.

### IPv6

Turn on **Enabled** in the **IPv6** area to use IPv6. The **Link-Local Address** is made from the MAC address. The **Global Address** depends on the setting in the list:

* Link-local only - use only the link-local address.
* Stateless Autoconfiguration - make an address from the information that a router on the network sends.
* Manually assigned - use the IPv6 address entered.

### Additional Settings

* **Custom TCP MSS** - sets the largest amount of data, in bytes, that one TCP segment can carry. Enter a value from 20 to 1460. The default is 1460.
* **Enable Rapid TCP ACK** - acknowledges received TCP data immediately instead of waiting a short time.

### TCP/IP Status Table

While Vehicle Spy is online, the status table in the lower area of TCP/IP view (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smSix.gif)) shows the connections of all interfaces. To close an established TCP connection, click the close button in its **State** cell. Closed connections stay in the table until the next time Vehicle Spy goes online.

**Table 2: TCP/IP Status Table**

| TCP/IP Column | Description                                                                                                                                                      |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Remote IP     | IP address that Vehicle Spy is trying to connect to.                                                                                                             |
| Remote port   | Port number that Vehicle Spy is trying to connect to.                                                                                                            |
| Local IP      | IP address being used by Vehicle Spy.                                                                                                                            |
| Local port    | Port number being used by Vehicle Spy.                                                                                                                           |
| State         | Current state of the connection, such as LISTEN, SYN_SENT, ESTABLISHED, or CLOSED. UDP connections show UDP.                                                     |
| Rx seq #      | Last sequence number received by Vehicle Spy.                                                                                                                    |
| Rx window     | Width (in bytes) of the sliding receive window.                                                                                                                  |
| Rx count      | The number of segments received by Vehicle Spy.                                                                                                                  |
| Tx seq #      | Last sequence number transmitted by Vehicle Spy.                                                                                                                 |
| Tx window     | Width (in bytes) of the sliding transmit window.                                                                                                                 |
| Tx count      | The number of segments transmitted by Vehicle Spy.                                                                                                               |
| Re-Tx count   | The number of segments retransmitted by Vehicle Spy.                                                                                                             |
| Error count   | The number of errors detected for the TCP/IP connection.                                                                                                         |
| Comments      | More details about the state of the TCP/IP connection                                                                                                            |
