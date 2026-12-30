# SecOC

SecOC (Secure Onboard Communication) protects messages on a vehicle network. The sender adds a freshness value and an authentication code (MAC) to each secured PDU. The receiver checks both, so it can tell if a PDU was changed, was sent by someone without the key, or is an old one sent again.

The **SecOC** view checks the secured PDUs that Vehicle Spy receives, and shows how many passed and how many failed. To open it, select [Spy Networks](./) -> SecOC.

![Figure 1: The SecOC view.](../../.gitbook/assets/secoc-view.png)

### Before You Start

The SecOC view needs an Enterprise license.

Vehicle Spy finds the secured PDUs in the databases of the current [platform](../main-menu-setup/setup-platforms.md). In [Network Databases](../main-menu-setup/network-databases.md), import an ARXML file that describes them, or use a VSDB file that was made from one. If the VSDB file was made with an older version of Vehicle Spy, import the ARXML file again.

Vehicle Spy checks secured PDUs on CAN, CAN FD, and Ethernet networks. They must use the AES-128 CMAC algorithm. If the import finds a secured PDU that Vehicle Spy cannot check, it reports an error for that PDU.

### Check Secured PDUs

1. Make sure that **Enable SecOC Verification** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)) is on. It is on in a new setup.
2. Click **Load Key File...** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)) and select the file with your keys. The number of keys is shown next to the buttons.
3. If your PDUs use a GM MACT file, click **Load MACT...** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)) and select it.
4. Take Vehicle Spy [online](../../basic-operation-of-vehicle-spy/running-and-stopping.md).

Each secured PDU appears in the list (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFive.gif)) when it is received. If the list stays empty, turn off **Show Only PDUs Seen on the Bus** to see every secured PDU in the database.

The counts start again each time Vehicle Spy goes online. They stay on the screen after it goes offline.

### Key File

A key file is a text file (.txt or .csv) with one key on each line. Each key has 32 hex digits. Use one of these forms for the whole file:

* **ID,key** - the ID says which PDUs use the key. It is one of these:
  * The SecOC Data ID of the PDU, in hex, without 0x. Keep the zeros at the start: write 0123, not 123. The Data ID comes from the database. It is not the ID that is shown in the list.
  * The sender, in hex with 4 digits, as shown in the **Sender** column.
  * A key slot, from 2 to 100, in decimal.
* **key** only - the first line is the key for key slot 2, the next line is for slot 3, and so on.

Key slots work only with a MACT file, which says which slot each PDU uses. If the MACT file lists a PDU, Vehicle Spy uses the key for that slot.

Blank lines and lines that start with # are ignored. This example has a key for Data ID 0x0123, and a key for key slot 5 of a MACT file:

```
# Example keys
0123,00112233445566778899AABBCCDDEEFF
5,FFEEDDCCBBAA99887766554433221100
```

If a line has a mistake, Vehicle Spy shows its line number and does not load the file. The keys that were loaded before stay in use.

If no key file is loaded, Vehicle Spy uses a key that is all zeros. If a key file is loaded but has no key for a PDU, the result for that PDU is **No Key**.

The keys in the file are not encrypted, so keep the file in a safe place. The setup file saves the locations of the key file and the MACT file, but not the keys.

To stop using a file, click **Clear Key File** or **Clear MACT**.

### Read the Results

The list is grouped by network. If the PDUs carry a sender, they are also grouped by sender, and the ones that were not received yet are under **Not Received**. The rows in bold show the totals of each group.

**Table 1: SecOC Columns**

| Column            | Description                                                                     |
| ----------------- | ------------------------------------------------------------------------------- |
| Name, Network, ID | The PDU, its network, and its arbitration ID or PDU header ID.                  |
| Counter Sync ID   | The ID of the GM Counter Sync message that belongs to the PDU, if it has one.   |
| Sender            | The ID of the sender, if the PDU carries one.                                   |
| Key Slot          | The key slot from the MACT file, and the name of the module that sends the PDU. |
| Total             | How many times the PDU was seen.                                                |
| Passed            | How many passed the check. Shown in green.                                      |
| Failed            | How many failed, for any reason that Table 2 counts as Failed. Shown in red.    |
| Syncing           | How many are not confirmed yet. These are not failures.                         |
| Auth Failed       | How many had a MAC that does not match.                                         |
| Freshness Failed  | How many had a MAC that matches, but a freshness value that is not new.         |
| Last Result       | The result of the last PDU. See Table 2.                                        |
| Last Failure      | The reason for the last failure.                                                |
| Last Failure Time | The time of the last failure, in seconds, as in the Messages view.              |
| Freshness Value   | The freshness value of the last PDU that passed.                                |

**Table 2: SecOC Results**

| Result                | Meaning                                                                                                                    | Counted as |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------- | ---------- |
| Passed                | The MAC matches and the freshness value is new.                                                                            | Passed     |
| Authentication Failed | The MAC does not match. The key may be wrong, the data may have changed, or the PDU may be an old one that was sent again. | Failed     |
| Freshness Failed      | The MAC matches, but the freshness value is not new. The PDU may be an old one that was sent again.                        | Failed     |
| PDU Too Short         | The PDU is too short to hold the freshness value and the MAC.                                                              | Failed     |
| No Key                | The key file has no key for this PDU.                                                                                      | Failed     |
| Not Synchronized      | Vehicle Spy does not know the complete freshness value yet. If this does not change to Passed, check the key.              | Syncing    |
| Untrusted             | The MAC matches, but Vehicle Spy needs another PDU to confirm the freshness value.                                         | Syncing    |

### Filter, Reset, and Save

Use the controls above the list (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFour.gif)):

* **Filter** - shows only the PDUs whose name or ID contains the text.
* **Show Only PDUs Seen on the Bus** - hides the PDUs that were not received. It is on by default.
* **Show Only Failures** - shows only the PDUs that failed at least once.
* **Reset All Counters** - sets all counts to zero, and forgets the last freshness values that were received.
* **Save Summary** - saves the PDUs in the list to a .csv file, with a count for each result. PDUs that are hidden by a filter are not saved.

If you load or clear a key file or a MACT file after PDUs were counted, a red note says that the older counts are still included. Click **Reset All Counters** to start again with the new keys.

### Send Secured PDUs

Vehicle Spy can also add the freshness value and the MAC to the messages that it sends. In the [Messages Editor](message-editor/), select the message on the **Transmit** tab. If the database marks the message as secured, **Protection** is set to **SecOC**. If you select **None**, the message is sent without a valid freshness value and MAC.

Vehicle Spy uses the same key file and MACT file. Make sure that the key file has a key for each message that you send. **Enable SecOC Verification** is only for checking. It does not change the messages that Vehicle Spy sends.
