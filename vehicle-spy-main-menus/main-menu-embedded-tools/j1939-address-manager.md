# J1939 Address Manager

J1939 requires every node on the network to claim a unique address before transmitting any data. Vehicle Spy supports this requirement with the [Embedded Tools](./) -> J1939 Address Manager\* that allows you to claim and view J1939 network addresses.

\*Note: **Enable J1939** must be on in the Tools -> Options, [Spy Networks tab](../main-menu-tools/tools-options/options-spy-networks-tab/) to see this selection.

![Figure 1: Use the J1939 Address Manager to claim and view network addresses.](../../.gitbook/assets/spyJ1939AddrManager.gif)

In **Network** at the top of Figure 1, select which [Network](../main-menu-spy-networks/networks/setup-a-network.md) to work with. The rest of the view contains two areas. The left side is for claiming addresses. The right side shows the addresses that are in use.

### Claim a J1939 Address ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)

1. Enter the **Network address** in hexadecimal, from 00 to FD.
2. Enter the 8 bytes of the **Network name** in hexadecimal. If two nodes claim the same address, the node with the lower name gets it. Vehicle Spy compares the names from the first byte.
3. Click **Add**. The address appears in **Addresses to claim**.
4. Take Vehicle Spy [online](../../basic-operation-of-vehicle-spy/running-and-stopping.md).

If **Claim on startup** is on, Vehicle Spy claims all of the addresses in the list each time it goes online. This is on by default. To claim an address yourself while Vehicle Spy is online, select it in the list and click **Claim Now**.

To take an address off the list, select it and click **Remove**. To change the name of an address, remove it and add it again. The list is saved in the setup file.

### View J1939 Addresses ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)

The **J1939 network address status** table shows the addresses on the selected network:

* **Locally claimed** - Vehicle Spy has claimed the address.
* **Remotely claimed** - messages from this address were seen on the network. The name is all zeros if no claim message was received.
* **Remotely claimed - local claim lost** - Vehicle Spy tried to claim the address or had claimed it, but another node with a lower name got it.

If **Request status on startup** is on, Vehicle Spy asks all nodes on the network to report their addresses when it goes online. This is on by default. It is done only for networks where Vehicle Spy claims an address at startup. To ask again, click **Request Claimed Addresses**.

To stop using an address that Vehicle Spy has claimed, select it and click **Release Address**. If the address is still in **Addresses to claim** and **Claim on startup** is on, Vehicle Spy claims it again the next time it goes online.
