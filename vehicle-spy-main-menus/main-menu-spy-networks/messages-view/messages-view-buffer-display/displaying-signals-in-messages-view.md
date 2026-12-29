# Displaying Signals in Messages View

[Messages view](../) displays message traffic, but it can also display the [signals](../../message-editor/message-signals/) within each message.

Messages that contain defined signals have an arrow located just to the right of the buffer progress display (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)). Simply click on the arrow (it will point down) and the associated signals will appear below the message. Click it again to hide the signals. In Scroll mode, a click affects only that one row. Hold **Ctrl** while you click to show or hide the signals in every row of that message.

To show or hide the signals of all messages at once, hold **Ctrl** and **Shift** while you click an arrow.

Notice that activity highlighting present in the message DataBytes is applied to changing signal values as well. Gray indicates fast changing data (<= 1s) and blue indicates slow changing data (> 1s).

Also notice the small up/down arrowhead after the signal value. It indicates if the data has increased or decreased from the last time it was received.

![Figure 1: Viewing message signals in Messages view.](../../../../.gitbook/assets/spymonsignals.gif)
