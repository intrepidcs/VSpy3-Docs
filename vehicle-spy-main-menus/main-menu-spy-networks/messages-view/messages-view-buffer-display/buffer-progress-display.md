# Buffer Progress Display

[Messages view](../) uses a circular buffer. This means that when the buffer is full, the oldest data in the buffer is overwritten. Therefore, if you [set up a buffer](../messages-view-bottom-toolbar/messages-view-setup.md) of 1000 messages, you will always have the 1000 most recent messages in your buffer.

The Buffer Progress Display (Figure 1) shows how full your buffer is and if it has overflowed. For example, with a buffer of 1000 messages, an overflow happens every time 1000 messages have been written to the buffer.

The current position in your buffer is shown as a black line. While Vehicle Spy is online, the gray level is how full the buffer is, and a light band moves up the gray area. In **Figure 1:** ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif) notice a buffer is starting to be filled. In **Figure 1:** ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif) the buffer has overflowed. The whole bar is gray, and the black line has started again from the bottom.

The gray level always counts every message, even when a [filter](../messages-view-filter-bar/) is on. The black line counts only the messages that pass the filter.

When Vehicle Spy goes offline, the whole bar turns gray, even if the buffer was not full. The bar then represents only the messages that were collected.

![Figure 1: The Buffer Progress Display shows the status of the Messages buffer.](../../../../.gitbook/assets/spymonbuffprog.gif)
