# MEP Setup - Properties

Please refer to the numbered areas in Figure 1 below as the [MEP Setup](./) Properties tab features are explained.

### ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif) **ECU Long Description & Checkboxes**

The ECU Long Description field displays the ECU description from the A2L file. The checkboxes below the description control various features:

* _Generate Read for every Write_ - read back and verify data after every calibration written to the ECU.
* _Upload memory on characteristic open_ - upload and display the latest data from the ECU when a calibration is opened for editing.
* _Intel address encoding_ - use Intel byte ordering (most significant byte last) for memory addressing.
* _Auto start MEP when VSpy goes online_ - start VSpy in "Run with MEP" mode everytime it goes online.
* _SHORT\_UP Supported_ - enable if the ECU supports the Short\_Upload command (CCP $0F or XCP $F4). This setting is typically set by the A2L file.
* _Apply "working page" offset_ - for XCP, switch the ECU to its working calibration page when MEP connects. This is available when the A2L file defines memory pages.

### ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif) **ECU Upload / Download**

Click the "Force upload from ECU" button to update all MEP calibration and measurements with the current data from the ECU. Click the "Force download to ECU" button to update all ECU calibrations with the current data in MEP. A status bar indicates the progress of the upload or download event.

### ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif) **ECU State**

Click the Connect/Disconnect button to start and stop the CCP/XCP link between MEP and the ECU. The current state of the CCP/XCP connection is displayed next to the button. If enabled "Automatically Reconnect" will attempt to reconnect if a disconnect is detected.

![Figure 1: The MEP Setup Properties tab](../../../../.gitbook/assets/spyMEPSetupProperties.gif)

Please continue to refer to Figure 1 as the remaining Properties tab features are explained.

### ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFour.gif) **Network**

Determines which [Network](../../../main-menu-setup/setup-a-network.md) that MEP will use for the CCP link with the ECU.

### ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFive.gif) **Communication Protocol**

Select between CCP (CAN Calibration Protocol) or XCP (Universal Calibration Protocol). Each protocol has a command set and requirements established by ASAM specifications that define the link between Vehicle Spy MEP and the ECU.

### ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smSix.gif) **On Start Memory Load**

These actions (when enabled) will occur every time Vehicle Spy goes online in MEP mode:

* _Upload from ECU_ - update MEP calibrations and measurements with data uploaded from the ECU.
* _Use stored data_ - do nothing and use whatever data is currently in MEP.
* _Download to ECU_ - update ECU calibrations with data from MEP downloaded to the ECU.

### Event Setup

Click the **Event Setup ...** button (Figure 1: ![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smSeven.gif)) to see the events defined in the A2L file (Figure 2). Events are used for [event based data acquisition](../data-acquisition-with-ccp-xcp.md) with CCP/XCP. Events are optional and not all ECUs support them. The number (in decimal) in the **Event** column is specific to an ECU's implementation and might not work if it is not part of the original A2L file.

* **Decimation Rate** - lowers the rate at which selected channels are logged. It applies to collections that log only the items selected on the Channels tab.
* **Prescaler** - controls how often the ECU sends the data of an event. For example, 1 sends it on every event and 10 on every 10th event. It is used only when the XCP ECU reports that it supports prescalers.
* **Duplicate** - adds a copy of the selected event to the list, for example to use the same event with a different decimation rate. **Remove** deletes a copy.

![Figure 2: The MEP Event Setup dialog.](../../../../.gitbook/assets/spyMEPEventSetup.gif)

### CAN Identifiers

The CAN identifiers are on the **Transport Layer** tab. They are the CAN IDs of the CCP requests transmitted by MEP and the responses received from the ECU. In some cases, a secondary Station ID is also used to properly address an ECU.

### ASAP2

The A2L file settings are on the **A2L** tab. Click the reload button to remap the memory address and size of all items in the A2L data item tree based upon the A2L file selected. This can save setup time if memory mapping has changed in the A2L file. If "Auto reload on open" is enabled then the A2L file is reloaded everytime the Vehicle Spy [vs3 setup file](../../../../basic-operation-of-vehicle-spy/create-open-and-save-vehicle-spy-setups.md) is opened.

### DAQ Delays

The delay times for the High, Normal, and Low rates are set in the **Polling / Decimation Setup** area on the [VehicleScape DAQ - Channels tab](../../vehiclescape-daq/vehiclescape-daq-channels-tab.md). They are used in [standard data acquisition](../data-acquisition-with-ccp-xcp.md) with CCP/XCP.
