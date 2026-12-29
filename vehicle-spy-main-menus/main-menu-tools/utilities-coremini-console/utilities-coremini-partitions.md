# Utilities: CoreMini Partitions

CoreMini logging supports the use of partitions on the SD card. Partitions split the card into parts, so separate captures or events can be logged to different places. Partitions are configured on the **SD Card Partition** tab of the [CoreMini Console](./) (Figure 1).

![Figure 1: The SD Card Partition tab.](../../../.gitbook/assets/spyCoreMiniPartition.gif)

### Set Up Partitions

1. On the [Advanced Settings](utilities-coremini-advanced-settings.md) tab, turn off **Retain Old Data**. It is on by default, and it limits the script to one partition.
2. On the **SD Card Partition** tab, select the size of the SD card in **Expected Card Size**. Vehicle Spy uses it to calculate the sizes in the table. If you have not entered a number of divisions, it also sets that number.
3. Enter the **Number Of Divisions**.

The table shows the size of each partition in bytes, and how many messages it can hold. The values are updated when the script compiles. If there are more than 8 divisions, the table has only one row, which shows the values for one partition.

If there are 8 divisions or fewer, the table has a row for each division and shows which partition it uses. Divisions that show the same partition share it, so their data is not logged to different places. Check the table before you send the script.

### Select a Partition in a Script

To choose the partition to log to, set **Logging Buffer Index** in a [Script Function block](../../main-menu-scripting-and-automation/function-blocks/function-blocks-types/script-type-function-block.md). It is in the [Expression Builder](../../../shared-features-in-vehicle-spy/shared-features-expression-builder.md) under Physical IO -> NeoVI FIRE Misc.

Valid values are 0 to one less than the number of partitions. For example, if there are 8 partitions, the valid values are 0 to 7. If divisions share a partition, there are fewer partitions than divisions.
