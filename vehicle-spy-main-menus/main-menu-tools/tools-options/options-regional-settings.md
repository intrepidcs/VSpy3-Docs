# Options: Regional Settings

The [Tools](../) -> [Options](./) -> Regional Settings tab controls the format of the [Messages view column](../../main-menu-spy-networks/messages-view/messages-view-column-headers.md) called **Timestamp**. The Timestamp is the date and time from the real-time clock of the connected hardware, if the hardware supports it. The tab also has a time offset for Vector exports and the Welcome screen option.

* **Time** - Choose a 12-hour or 24-hour clock, the separator between hours, minutes, and seconds, and the separator before the fraction of a second (**Ms Separator**). **AM/PM Format** is available only with the 12-hour clock.
* **Date** - Choose the order of the day, month, and year, and the separator between them.
* **Result** - Choose whether the date or the time is shown first. An example of the finished format is shown next to these options.
* **Message Display Time Zone** - Choose the time zone used for the Timestamp column. You can use UTC, the local time zone of your computer, or another time zone from the list.
* **Vector Formats (ASC/BLF) Export Time Offset** - Shifts the recorded start date and time of files exported to Vector formats, by up to 12 hours. For example, enter `-2:00:00` to subtract two hours, `30:00` to add 30 minutes, or `-15` to subtract 15 seconds.
* **Enable Welcome Screen (File -> New)** - Shows the Welcome screen when Vehicle Spy starts and when you create a new setup.

The **Time**, **Date**, and **Result** settings are shared with the [Advanced Extractor Options](../utilities-extract-export/utilities-extract-from-sd-card.md), Regional Settings tab. Changing them in one place changes them in the other.

![Figure 1: Use the Regional Settings tab to control the Timestamp format in Messages view.](../../../.gitbook/assets/spyRegionalSettings.gif)
