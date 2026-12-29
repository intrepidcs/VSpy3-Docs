# Setup a Network

Use the **Networks** view to set up the networks in your Vehicle Spy setup. To open it, choose [**Spy Networks**](../) **> Networks**. Click **Properties** to show the settings described here. Click **Statistics** to show the [Network Statistics](network-statistics.md).

Each row in the table is one network (Figure 1). To change a setting, double click its cell and select or type a value. Most settings can be changed only while Vehicle Spy is offline. For virtual networks, such as TCP, you can change only the color.

### Toolbar

* **+** and **-** - add a network or delete the selected networks. Virtual networks cannot be deleted.
* **Hide unused networks** (crossed-out eye button) - hides the networks that are not in use. See the **Hidden** column below.
* **Available networks** (plug button) - shows only the networks that the connected hardware supports. Virtual networks are always shown.
* **Lock Settings** - protects the table from changes. While the settings are locked, Vehicle Spy does not ask about [baud rate conflicts](setup-a-network.md#baud-rate-conflicts). It writes the baud rates in the setup to the hardware.
* **Save as Default** - saves the networks as the defaults for Vehicle Spy.
* **Restore Program Defaults** - replaces the networks with the ones that come with Vehicle Spy. This also removes the defaults that you saved.
* **Hardware Setup...** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smSeven.gif)) - opens Device Explorer, where you can change other settings in the hardware. If Vehicle Spy is online, it asks you to stop first.

### Columns

* **Description** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)) - the name of the network. This name appears throughout Vehicle Spy. Each network needs a different name.
* **Hardware** - the device that the network uses. **Default** is the right choice when you use one device.
* **Network** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)) - the hardware channel for this network.
* **Protocol** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)) - the base protocol of the network. To change it, set **Network** to **(None)**, change the protocol, and then select the network again.
* **Setup Baud** and **Setup FD Data Baud** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFour.gif)) - the baud rates saved in the setup file. The FD data baud rate is for CAN FD.
* **Hardware Baud** and **Hardware FD Data Baud** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smSix.gif)) - the baud rates set in the hardware. Vehicle Spy shows them while it is online.
* **Bus State** - the state of the bus that the hardware reports while Vehicle Spy is online.
* **Database Network** - the network whose database this network uses. **(Default)** uses its own.
* **Color** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFive.gif)) - the color of the network.
* **Hidden** - controls the network when **Hide unused networks** is on. **Show** always shows it and **Hide** always hides it. **Auto** shows it only if it has traffic, or if your setup or database has messages for it. To set all networks at once, right click the table and select **Hide All**, **Show All**, or **Auto Show All**.
* **Presentation Network** - shows the messages received on this network as if they came from the network you select here.

The **Color** setting allows you to [filter networks by color](../messages-view/messages-view-bottom-toolbar/color-filters.md) in the [Messages](../messages-view/) view.

### Baud Rate Conflicts

Vehicle Spy compares the setup baud rates with the hardware baud rates when it goes online. If they do not match, it opens the Networks view and shows the conflicts in red. Click one of these buttons:

* **Use Setup Baud Rates** - writes the baud rates from the setup to the hardware.
* **Use Hardware Baud Rates** - copies the baud rates from the hardware to the setup.

Vehicle Spy checks the baud rates only if [Enable Bit Rate Sync](../../main-menu-tools/tools-options/options-spy-networks-tab/) is turned on in **Tools > Options**.

![Figure 1: Setup networks in Networks view.](../../../.gitbook/assets/spynetsetup.gif)
