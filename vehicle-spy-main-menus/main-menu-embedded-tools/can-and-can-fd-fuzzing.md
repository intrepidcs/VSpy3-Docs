---
description: CAN and CAN FD Fuzzing with Vehicle Spy Enterprise Plus
---

# CAN and CAN FD Fuzzing

Fuzzing is a way to find weaknesses in an ECU or network. It sends many messages with random or changing data, and you watch how the network reacts. The Fuzzer in Vehicle Spy works with CAN and CAN FD networks. A Vehicle Spy Enterprise Plus license is needed.

**Important:** Use the Fuzzer only on a test network. Random messages can make ECUs behave in ways that are not expected. Do not use it on a vehicle that is being driven.

To open the Fuzzer, select [Embedded Tools](./) -> Fuzzer.

![Figure 1: The Tests tab of the Fuzzer.](../../.gitbook/assets/image7.png)

### Create a Test

1. On the **Tests** tab, click **New** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)).
2. Enter a name in **Test name** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)).
3. To get the same random data each time you run the test, turn on **Use fixed random seed** and enter a **Seed**. If this is off, Vehicle Spy uses a new seed for each run.

A test has one or more targets, and each target has one or more fuzz regions.

### Add a Target

A target is a message that the Fuzzer sends again and again.

1. Click **New target** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)), and then select **New CAN fuzzer** and one of these:
   * **Blank** - starts with a message in which all bits are 0.
   * **Template from database** - starts with a CAN message from your setup. The list shows only messages that have signals. You can enter the values of its signals under **Template**.
2. Select the network, and the message if you use a template.
3. Under **Properties**, set these values:
   * **Network** - the network to send the message on.
   * **Period (s)** - the time between messages. The default is 0.1 seconds.
   * **Jitter (s)** - a random time that is added to or taken from the period. For example, with a period of 0.5 and a jitter of 0.01, the time between messages is from 0.49 to 0.51 seconds.

### Add Fuzz Regions

A fuzz region is a group of bits in the message that the Fuzzer fills in.

1. Select the target, and then click **New fuzz region** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFour.gif)), and then select the type:
   * **Random** - random data in each message.
   * **Counter** - a number that goes up by 1 in each message.
   * **Fixed** - always the same number. Enter it in the **Value** column.
2. In the bit grid (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFive.gif)), drag the ends of the region to change its size, or drag the middle to move it. A new region has 8 bits. The first one starts at the first bit of the arbitration ID.

The columns of the grid are the arbitration ID, the **Remote**, **BRS**, **Xtd**, and **FD** bits, the DLC, and the data bytes. For a blank target, set the DLC too, or the messages have no data bytes. For CAN FD messages, set the **FD** bit to 1.

If regions overlap, the lower one in the list is used. Use **Move up** and **Move down** to change the order.

### Attach Function Blocks (Optional)

Select a target, and then click **Attach Function Blocks** to select function blocks that start and stop together with the test. The list shows only function blocks that use Manual Start.

### Run a Test

1. Take Vehicle Spy [online](../../basic-operation-of-vehicle-spy/running-and-stopping.md).
2. Select the test, and then click **Start test**. Use the [Messages view](../main-menu-spy-networks/messages-view/) to see the messages (Figure 2).
3. Click **Stop test** to end the test.

![Figure 2: Fuzzer messages in the Messages view.](../../.gitbook/assets/image9.png)

### View Earlier Runs

The list below the tests shows each run with its start and finish time (Figure 3). Select a run to see the configuration and the seed that were used. To run it again with the same random data, click **Clone new test from this configuration** while Vehicle Spy is online. This adds a new test with the same seed.

The tests are saved in the setup file. The list of runs is not saved, and is cleared when you open another setup.

![Figure 3: The list of runs, with a finished run selected.](../../.gitbook/assets/image16.png)

### Use Templates

Templates let you use the same test in more than one setup. They are saved as .json files. Use the **Templates** tab (Figure 4) to create and edit them.

1. In the list on the left, click **New**.
2. Click **New Configuration** to add a test.
3. Select the test and click **New Target**. Then select the target and click **New Fuzz Region**. Enter the values in the **Value** column:
   * **Key** - the seed of the test. If it is empty, a new seed is used for each run.
   * **Type** of a target - **Blank**, or a message.
   * **Type** of a region - **Random**, **Counter**, **Fixed**, or **Signal**. **Signal** is available only if the target is a message.
   * **Range** of a region - a part of the message, such as **ArbID** or **DLC**, or a range of data bytes. For example, 000-007 is the first 8 data bytes. For a **Signal** region, this is the signal.
4. Click **Save** or **Save As**.

To make a test from a template, select the template and click **Generate**. This adds one test for each configuration in the template. If you select function blocks in the list on the left first, they are attached to all targets of the new tests.

![Figure 4: The Templates tab of the Fuzzer.](../../.gitbook/assets/image10.png)
