# E2E

E2E (End-to-End) protection lets a receiver find out if a message was lost, repeated, or changed on its way through the vehicle. The sender adds a counter to each protected message, and most E2E profiles also add a checksum (CRC). The receiver checks both.

The **E2E** view checks the protected messages and PDUs that Vehicle Spy receives, and shows how many were OK and how many failed. To open it, select [Spy Networks](./) -> E2E.

![Figure 1: The E2E view.](../../.gitbook/assets/e2e-view.png)

### Before You Start

The E2E view needs an Enterprise license.

Vehicle Spy reads the E2E settings from the databases of the current [platform](../main-menu-setup/setup-platforms.md). In [Network Databases](../main-menu-setup/network-databases.md), select a DBC file or import an ARXML file that describes the E2E protection, or use a VSDB file that was made from one.

You do not need to set up anything else. If a database uses an E2E profile that Vehicle Spy does not support, the [Problem Log](../main-menu-tools/tools-problem-log.md) shows its name, and the messages that use that profile are not checked.

### Check Protected Messages

Take Vehicle Spy [online](../../basic-operation-of-vehicle-spy/running-and-stopping.md). Each protected message appears in the list (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)) when it is received.

If the list stays empty, clear the **Filter** box, and turn off **Show Only Messages Received** and **Show Only Failures**. The list then shows every protected message in the database, and the protected messages on the **Receive** tab of the [Messages Editor](message-editor/). Some PDUs appear only after they are received. If the list is still empty, make sure that the database describes the E2E protection.

### Read the Results

The list is grouped by network. The rows in bold show the totals of the messages that are shown for each network.

**Table 1: E2E Columns**

| Column            | Description                                                                            |
| ----------------- | -------------------------------------------------------------------------------------- |
| Name, Network, ID | The message or PDU, its network, and its arbitration ID or PDU header ID.              |
| Profile           | The E2E profile from the database. It sets how the counter and the CRC are used.       |
| Checked           | How many times the message was checked.                                                |
| OK                | How many passed the check. Shown in green.                                             |
| OK, Some Lost     | How many passed, but with some messages lost before them.                              |
| Failed            | The total of Repeated, Wrong Sequence, and Error. Shown in red.                        |
| Repeated          | How many had the same counter value as the message before.                             |
| Wrong Sequence    | How many had a counter that skipped more values than the profile allows, or went back. |
| Error             | How many had a CRC that does not match, or data that cannot be checked.                |
| Last Result       | The result of the last check. See Table 2.                                             |
| Last Failure      | The result of the last check that failed.                                              |

If a message has more than one protected part, each part is checked and counted.

**Table 2: E2E Results**

| Result         | Meaning                                                                                                                          | Counted as      |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| OK             | The CRC matches and the counter has the next value.                                                                              | OK              |
| Initial        | This is the first message, so there is no counter value to compare it with. Some profiles do not use this result.                | OK              |
| OK, Some Lost  | The counter skipped some values, but not more than the profile allows.                                                           | OK, Some Lost   |
| Repeated       | The counter did not change. The same message may have been sent again.                                                           | Repeated        |
| Wrong Sequence | The counter skipped more values than the profile allows, or went back. Messages may be missing.                                  | Wrong Sequence  |
| Wrong CRC      | The CRC does not match. The data may have changed, or the Data ID in the database may be wrong.                                  | Error           |
| Error          | The CRC, the Data ID, or the length does not match, or the data cannot be checked, for example because the message is too short. | Error           |
| Sync           | The counter is being followed again after a Wrong Sequence. This is not a failure.                                               | Only in Checked |
| No New Data    | There was no new data to check. This is not a failure.                                                                           | Only in Checked |

### Filter, Reset, and Save

Use the controls above the list (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)):

* **Filter** - shows only the messages whose name, ID, or profile contains the text.
* **Show Only Messages Received** - hides the messages that were not received. It is on by default.
* **Show Only Failures** - shows only the messages that failed at least once.
* **Reset All Counters** - sets all counts to zero. If **Show Only Messages Received** is on, the messages leave the list until they are received again.
* **Save Summary** - saves the messages in the list to a .csv file, with their counts and last results. Messages that are hidden by a filter are not saved.

### Send Protected Messages

Vehicle Spy can also add the E2E counter and CRC to the messages that it sends. In the [Messages Editor](message-editor/), copy a protected message from the **Database** tab to the **Transmit** tab. Vehicle Spy fills in the counter and the CRC when it sends the message, so you do not need to set them.

Protected PDUs that you send from the [Tx Panel](transmit-panel/) also get the counter and the CRC.
