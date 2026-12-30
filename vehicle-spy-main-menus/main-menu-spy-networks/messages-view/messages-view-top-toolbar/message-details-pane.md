# Message Details Pane

### Overview

The Details pane shows what is inside a single message line in the [Messages view](../). It also helps you find and decode unknown signals when you do not have a database. This makes it a useful companion to the other [Reverse Engineering](reverse-engineering.md) features.

Open the pane with the **Details** button on the Messages view [top toolbar](./), then click a message. To keep the selected message in place while you study it, click **Pause** or switch to Stack mode. The Details button requires a Vehicle Spy Professional license or higher.

To show the pane in its own window, click the button at the right end of its title bar. Close that window to put the pane back in the Messages view.

The pane has two tabs:

* **Details** - The decoded content of the message (Figure 1).
* **Reversing** - Tools to find and decode an unknown signal (Figure 2). This tab is hidden for Ethernet, TCP, and UDP messages, where it does not apply.

### Details Tab

The Details tab shows the message's signals (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)), its data bytes in hexadecimal (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)), and a tree of the message's fields (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)). Select a signal to highlight its bytes in the hexadecimal view. This also works for a field in the tree, if the field is part of the data bytes. Right click the tree to use **Expand All**, **Collapse All**, or **Copy All**. Copy All copies the text of the whole tree to the clipboard.

![Figure 1: The Details tab shows the signals, the data bytes, and the fields of a message.](../../../../.gitbook/assets/message-details-tab.png)

### Reversing Tab

![Figure 2: The Details pane can help decode unknown signals within a message.](../../../../.gitbook/assets/spymondetailspane.gif)

The Reversing tab facilitates quick decoding of signals by displaying the individual bytes and bits of the message using the Vehicle Spy [activity highlighting](../messages-view-buffer-display/) feature. A click and drag interface then lets you select different parts of the message as the location of the proposed signal. A signal plot gives instant feedback about how the signal is being decoded.

### Summary of Steps <a href="#stepsummary" id="stepsummary"></a>

Here are steps to help decode an unknown signal with the Reversing tab:

1. Take Vehicle Spy online to collect messages.
2. Click on the message to decode so it's highlighted green in the [Messages view](../messages-view-buffer-display/).
3. Open the Details pane by clicking the **Details** button, then select the **Reversing** tab.\
   \--------
4. Select what signal type it might be. (**Analog**, **Digital**, **State Encoded**, or **Text**...see examples [here](../../message-editor/message-signals/message-signal-type.md))
5. Click-and-drag to highlight which bytes and bits the signal is in.
6. Watch the plot to see if the current decoding seems ok.
7. If signal is analog, determine its scaling factor and offset.
8. Repeat steps 4 to 7 until you narrow down what looks correct.\
   \--------
9. At the bottom of the Reversing tab, enter the signal Name, and the Units and Format if they are shown.
10. Click **Add Signal** to add it to the [Messages Editor](../../message-editor/messages-editor-overview.md) Receive table. If the message is already defined, the signal is added to that message.

The trickier steps (5 to 7) are described in more detail below.

### Step 5 - Highlight the Signal Location (Figure 3)

In the Bytes row along the top, a range of bytes are selected using click and drag to highlight them in yellow. The individual bit and nibble (4-bit) values are then shown in the Bits row below it. From here, a proposed signal is created by clicking and dragging over the desired bits to highlight them in yellow as well. As you change the definition of the signal, the current decoded value is plotted next to the byte/bit selection.

For analog and state encoded signals, also choose the byte order: **Big Endian (Motorola)** or **Little Endian (Intel)**. Enable **Signed Integer** if the signal can be negative. With Little Endian, hold **Ctrl** while you click or drag to add separate groups of bits to the selection. With Little Endian, **Invalid Bit Selection** appears if the selected bits do not form one continuous signal.

A digital signal is always one bit. A text signal uses whole bytes, so the Bits row is hidden.

![Figure 3: Click and drag to highlight bytes and bits in yellow to define the signal location within a message.](../../../../.gitbook/assets/spymondetailspane2.gif)

### Step 6 - Watch Feedback from the Plot (Figure 4)

As you change the signal location, the plot next to it shows the signal decoding with a time domain plot that has [Signal Plot](../../../main-menu-measurement/signal-views/signal-plot.md) features. When decoding an analog signal, the goal is to adjust its byte/bit location until its overall shape on the plot seems correct. Line slope and min/max values of the signal can be adjusted in the next step with scaling factors.

There is also an interesting frequency domain plot available that uses an FFT based on frequency of change per second that can eliminate unrealistic signal ranges since most signals that are functions of physical inputs will only change at a certain rate.

![Figure 4: Use the plot on the Details pane to see the highlighted bits being decoded.](../../../../.gitbook/assets/spymondetailspane3.gif)

### Step 7 - Determine Scaling Factor and Offset for Analog Signals (Figure 5)

Once an acceptable location of an analog signal has been selected, the Details pane offers help for determining the signal scaling and offset. The **scaling factor** **m** affects the slope or rate of change of the signal. The **scaling offset b** affects the min/max values of the signal.

The scaling values can be entered manually as fractions or as their decimal equivalents. For example, a common scaling factor to show 100% with an 8 bit signal can be entered for m as 100/255 or as 0.392157.

### Using Data Points (still using Figure 5)

The scaling values can also be generated by Vehicle Spy using data points. Simulate an engineering value by entering it in the **Data Point** field. The **Add 0** button adds a Data Point with a value of 0. After clicking the **Add** button, the raw value of the signal is sampled and then associated with that Data Point. Once two or more Data Points are added, Vehicle Spy will automatically determine the best fit scaling values.

To update the Raw Value for a data point just double click its Value. To remove one data point, click its Value then click the **Remove** button. To clear ALL data points from the list, click the **Clear** button. The **Zero Out** button resets the scaling factor to 1 and offset to 0, but leaves the data points untouched.

### Using a Tracking Signal (still using Figure 5)

An unknown signal can be decoded with help from a Tracking Signal as a reference. This would typically be used to decode an unknown signal in a normal mode message by using a known signal from a diagnostic message. Working with signals in normal mode messages is usually preferred because it can be done passively without spamming a network with diagnostic messages.

To set up a Tracking Signal click the **Tracking Signal** button. Use the [Expression Builder](../../../../shared-features-in-vehicle-spy/shared-features-expression-builder.md) to select a known signal. For example, this might be a signal value from a diagnostic job. Click **Ok** to close the Expression Builder then make sure the **Plot tracking signal** checkbox above the plot is enabled and the plot is set to **Time Domain (YvT)**. The Tracking Signal will now be shown on the plot as a useful visual reference to adjust your unknown signal towards.

With the plot set to **Time Domain (YvT)**, enable the **Use Tracking Signal** checkbox below the **Data Point** field to fill that field with the current value of the Tracking Signal. Each click of **Add** then pairs that value with the raw value of the unknown signal.

![Figure 5: Use Data Points or a Tracking Signal to help determine scaling values for analog signals.](../../../../.gitbook/assets/spymondetailspane4.gif)
