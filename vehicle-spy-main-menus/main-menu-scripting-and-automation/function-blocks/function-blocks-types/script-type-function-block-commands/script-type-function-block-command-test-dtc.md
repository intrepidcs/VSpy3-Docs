# Script Type Function Block Command: Test DTC

### Command Description

The **Test DTC** command checks the data in a receive message for specified Diagnostic Trouble Codes (DTCs). The result is stored in an [application signal](../../../application-signals/).

This command supports only J1939 DTCs.

### Value Field Parameters

A dialog box opens when you double-click in the **Value** field, allowing you to specify the DTCs you want to search for, which message to search, and where to store the results. An example can be seen in Figure 1; a full description of the parameters can be found below.

![Figure 1: Dialog box to set up a Test DTC command.](../../../../../.gitbook/assets/fb_test_dtc.gif)

### J1939 DTC Parameters

Enter the following values for a DTC you want to search for:

* **SPN:** The **Suspect Parameter Number** (0 to 524,287).
* **FMI:** The **Failure Mode Indicator** (0 to 31). You can check **Don't care** next to this value if you want to ignore the FMI.
* **SPN conversion method:** Always **Intel Format (all 19 bits)**. The command finds only DTCs that use this format.
* **OC:** The **Occurrence Count** (0 to 127). Again there is a **Don't care** option if this parameter is not relevant.

After making your selection, press the **Add** button next to the SPN box to add the specified DTC to the large box labeled **DTCs to look for in Rx message**.

If you want to enter more DTCs, repeat the process. You can also use the **Remove** button to delete an entry from the list, or press **Clear All** to delete all entries.

### Send results to application signal

Select the application signal to receive the result using the drop-down box here. The signal is set to the SPN of the first DTC in the message that matches an entry in the list. If no DTC matches, the signal is set to 0.

### Rx message

Select the receive message to search for the specified DTCs.

### Example

The script in Figure 2 uses the settings in Figure 1. Each time the message arrives, step 3 looks for the DTC and stores the result in the application signal **DTC Data**. If the DTC is found, the script sends a message.

![Figure 2: Example script using the Test DTC command.](../../../../../.gitbook/assets/fb_test_dtc_example.png)
