# Messages View Timestamping

[Messages view](../) is capable of displaying two different timestamp types.

The first type is **relative time stamping**. This is the time between this message and the previous one. In Stack mode, it is the time since the same message last appeared.

For example, if a message had a relative timestamp of 0.250 sec, then the previous message arrived 250 ms earlier.

The second type is **absolute time stamping**. This is the time from the start of the capture until that message was received. With connected hardware, the first message received after Vehicle Spy goes online is time zero.

Relative time stamping is the default in Vehicle Spy. The timestamp button (Figure 1) in the Messages view [top toolbar](./) shows the name of the current type: **Time Rel** or **Time Abs**. Click the button to switch to the other type. Tapping [predefined function key](../../../../shared-features-in-vehicle-spy/shared-features-predefined-function-keys.md) **F3 then A** also switches the timestamp type. If several Messages views are open, only one of them changes.

The timestamp button does NOT affect the contents of saved buffers. Buffers saved as .CSV files include both absolute and relative timestamps.

![Figure 1: The same messages with relative and absolute time stamping. Click the timestamp button to switch between them.](../../../../.gitbook/assets/spytimestamp.gif)
