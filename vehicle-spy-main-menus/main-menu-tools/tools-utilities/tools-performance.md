# Tools: Performance

The Performance dialog (Figure 1) shows how long Vehicle Spy takes to do its work. Use it to find out what is slowing Vehicle Spy down. To open it, select [Tools](../) -> [Utilities](./) -> Performance.

![Figure 1: The Performance dialog shows Vehicle Spy timing statistics.](../../../.gitbook/assets/spyPerformanceStats.gif)

Most rows show the latest value and the smallest (**Min**) and largest (**Max**) values. Click **Reset** to start the values again. After a reset, **Min** can show a large number until there is new data. Most values change only while Vehicle Spy is [online](../../../basic-operation-of-vehicle-spy/running-and-stopping.md).

### Vehicle Spy Statistics

* **Main Engine** - the time for one pass of the Vehicle Spy main loop. The rows below it show how that time is divided, for example between reading hardware, filtering messages, and running function blocks. The rows below **Main Engine** are measured only while the Performance dialog is open.
* **Current Display(s) (ms)** - the time to update the views that are open. This also changes while Vehicle Spy is offline.
* **Main Loop Interval (ms)** - the time between passes of the main loop. It should be close to the **Core loop** time on the [Performance tab](../tools-options/options-performance-settings.md) in Options.

If **Main Engine** is often longer than the core loop time, Vehicle Spy cannot keep up. Try a longer core loop time or a higher process priority on the Performance tab in Options, or stop function blocks that you do not need. If **Current Display(s)** is high, close views that you do not need.

### Database Loading Performance

**Entire Platform** is the time to load the last platform, and **Diagnostics** is the time to load its diagnostic database, in milliseconds.

### Device Performance

This area shows statistics for the hardware in **Select Device**.

* **Device main loop** - the time for one pass of the main loop inside the hardware.
* **USB Rx Throughput** - how much data Vehicle Spy receives from the hardware.
* **Hardware Tx FIFO Backlog** and **Kernel Driver Tx Buffer** - how much data is waiting on the PC to be sent to the hardware. A value that keeps growing means that messages are added faster than they can be sent.
