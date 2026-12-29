# Playback Type Function Block

### Overview

Playback type [function blocks](../) (sometimes called _playback blocks_) allow you to transmit the messages in a Vehicle Spy buffer file. The messages in the file are actually "played back" on the network in real time based on their timestamps. Typically you will play back a buffer that has been previously captured on a network, possibly using a [capture block](capture-type-function-block/). You can modify the buffer data if necessary, to test specific problems or scenarios.

With a Basic license, you can use one playback block.

### Creating a Playback Block

Create a new playback block by clicking the ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/function_block_toolbar_add.gif) button on the far left of the [function block toolbar](../function-blocks-toolbar.md), and then choosing **Playback** from the popup menu. Vehicle Spy will create a default playback block for you as shown in Figure 1, with the **Filter** tab selected.

![Figure 1: Default playback block setup.](../../../../.gitbook/assets/playback_block_default.gif)

### Renaming a Playback Block

Like any function block, a new playback block appears in the [function block list](../function-block-list.md) near the top of the function blocks area. You can rename the function block by double-clicking on the default (**Function Block 1**) and entering a more descriptive name.

The name entered in the function block list also appears at the top of the function block setup area for greater clarity.

### Filter Tab

Playback blocks are much simpler than [script type](script-type-function-block.md) or [capture type function blocks](capture-type-function-block/), and contain only three tabs. The [Start Tab](../function-block-start-tab.md) is common to all function block types. There you specify the block's **Start Type** and related options. The **Notes** tab is for your own notes about the block. The **Filter** tab, which you can see in Figure 1, contains the settings for the playback. They are described below.

### Generations

This option controls how many times the buffer is played back:

* **Continuous:** The buffer is continuously played back until the function block is stopped.
* **A Number of Generations:** The buffer is played back for the number of times specified (default 1).

### Data file to replay

Click the **Browse...** button to launch the standard Windows file picker dialog box, then navigate to the file you want to play back and select it.

You can play back these types of files:

* Vehicle Spy buffers: **.csv**, **.vsb**, and encrypted **.vseb**
* GM snapshots: **.snp**
* CANSniff logs: **.log**
* Vector logs: **.asc** and **.blf**
* MDF files: **.log** and **.dat**
* Wireshark captures: **.pcap** and **.pcapng**

### Skip Delays

Turn on **Skip delays longer than** to shorten long gaps in the file. Enter the longest delay that you want, in milliseconds. If the next message is further away than this, Vehicle Spy waits only this long and then sends it.

### LIN Replay Options

Use these options to choose what the block sends on LIN networks:

1. Select the data file, and then click **Scan File** while Vehicle Spy is offline. The list above the button fills with the LIN frames in the file.
2. Select an item in the list, and then click the plus button to add it to the box on the right:
   * **Master:** Sends the header of every LIN frame in the file.
   * **A frame ID:** Sends the response (the data) of that frame.
   * **All Frame IDs:** Adds every frame ID in the list.
   * **Master + All Frame IDs:** Adds both, so the block sends the headers and the responses.
3. To remove an item, select it in the box on the right and click the trash can button.

If you add only frame IDs, another LIN master must send the headers. The block does not send any other LIN frames from the file.

Your choices are cleared when you scan again or select a different data file.

### Replay Buffer Size (Embedded)

This is the memory that the block uses for playback when it runs in a [CoreMini](../../../main-menu-tools/utilities-coremini-console/). Enter a value from 16 to 63 kB. The default is 32 kB.

### Controlling the Playback

The controls at the bottom of the tab let you follow and change the playback:

* **Pause / Resume button:** Pauses the playback, or continues it from the same place. You can use it only while Vehicle Spy is online.
* **Position bar:** Shows how far the playback is, the total time of the file, and the speed. Drag in the bar to move to another place in the file.
* **Speed:** Move the slider, or type a value in the box next to it. A speed of 1 uses the recorded timing, 2 is twice as fast, and 0.5 is half as fast. The slider goes from 0.01 to 20.

### Applications

Playback blocks are generally used for diagnostic purposes. Usually live data is saved from a network and then played back, possibly after being altered.

### Playing Back a Captured Buffer

A common use of a playback block is to first collect network traffic and then play it back to test a particular network, ECU or set of ECUs. Here is a sample scenario:

1. A problem is found with the cluster on a durability vehicle.
2. Vehicle Spy is used to collect all the data on the vehicle network.
3. In the lab, Vehicle Spy is set up with a playback function block, and used to play back the collected data to the cluster on a test bench.
4. The vehicle problem is replicated on the bench so it can be addressed.

### Customizing a Buffer for Playback

Buffers saved in the standard **.csv** text format can be edited in a text editor or using a spreadsheet program such as Microsoft Excel. Be sure when modifying the data not to alter the basic structure of the file or remove any of the header lines, such as those containing network, protocol and baud rate information. After making your changes, save the file and then use it in the playback block.

One example of customization would be changing the data file to alter message timing. This could be useful if you wanted to isolate a particular message that was causing issues.
