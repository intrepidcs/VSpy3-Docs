# Messages View Buffer Display

The [Messages view](../) buffer display (Figure 1) is a window into the world of network messages and signals received and transmitted by Vehicle Spy. Toolbars both [above](../messages-view-top-toolbar/) and [below](../messages-view-bottom-toolbar/) the display contain many features to adjust its appearance to fit desired needs.

![Figure 1: The Messages view buffer display.](../../../../.gitbook/assets/spymonbufferdisplay.gif)

On the far left side is a [buffer progress display](buffer-progress-display.md) bar that shows how full the buffer is. Next to that are **arrows** that can be clicked to [show or hide signals](displaying-signals-in-messages-view.md) defined within each message.

The following icons indicate data defined in the [Messages Editor](../../message-editor/messages-editor-overview.md):

![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/MysteryMsgIcon.gif) Unknown message that is not defined.\
![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/RxMsgIcon.gif) Receive message.\
![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/TxMsgIcon.gif) Transmit message.\
![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/DBaseMsgIcon.gif) [Database](../../../main-menu-setup/network-databases.md) message.\
![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/DefinedSignalIcon.gif) Defined signal.

Messages that contain PDUs have their own icon.

Clicking on an icon opens a convenient [task menu](messages-view-task-menus.md) for performing common tasks quickly.

Clicking in the main display area highlights the entire row for easy reading. The highlight is green by default. Activity highlighting helps pinpoint changing data. In Stack mode, gray indicates fast changing data (rate <= 1s). Blue indicates slow changing data (rate > 1s). Data that stops changing gradually has its highlighting fade to white over about 5 seconds. In Scroll mode, data bytes that changed are highlighted in gray only.

You can also work with the names in the display:

* Hold **Ctrl** and click a message description or a signal name to rename it, then press **Enter**. The name also changes in the Messages Editor.
* Drag a message description or a signal name to add it to another view, such as [Signal List](../../../main-menu-measurement/signal-views/signal-list.md) or [Signal Plot](../../../main-menu-measurement/signal-views/signal-plot.md).

This works for receive, transmit, and database messages and their signals. It does not work for undefined messages or PDUs.

A horizontal scrollbar lets you see any [columns](../messages-view-column-headers.md) hidden from view. A vertical scrollbar lets you see messages hidden from view in Stack mode or review message history while [paused](../messages-view-top-toolbar/pause-messages-view.md) in Scroll mode.

Please check the following video for more details.

{% embed url="https://youtu.be/_YMMon-QX84?feature=shared" %}

