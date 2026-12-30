# ECU A2L Import Options

Use this dialog to choose how Vehicle Spy imports an A2L file into a new or existing ECU. To open it, click **Import** in the [ECUs view](./), choose the diagnostic protocol, and then choose **A2L**.

If the selected ECU uses the protocol you choose, Vehicle Spy updates that ECU. Otherwise, it creates a new ECU.

<figure><img src="../../../.gitbook/assets/ecu-a2l-import-options.png" alt=""><figcaption><p>ECU A2L dialog box</p></figcaption></figure>

* **The title bar** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)) shows whether you are updating an existing ECU or creating a new one.
* **A2L file**: the full path to the A2L file you want to import. Click the **...** button to open a file picker dialog. (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif))
* **Load CHARACTERISTIC items** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)) **checkbox**: Check this box if you want to import CHARACTERISTIC data elements from the A2L file as well as MEASUREMENT data elements. CHARACTERISTIC data elements are typically multi-dimensional values that are used for calibration, while MEASUREMENT data elements are typically intended for data acquisition. This setting will be remembered for future imports.
* **Expand arrays** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFour.gif)) **checkbox**: Check this box if you want to expand arrays or MATRIX data elements from the A2L file. If there was a MEASUREMENT data element that was specified as a MATRIX with 1000 items, checking this box would create 1000 individual items for data collection. With the box unchecked, only the first element will be created. This is a way to reduce the size of the channels list if you have a lot of array-type items that you're not interested in. This setting will be remembered for future imports.
* **EPK value** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFive.gif)): shown only for ISO 14229 ECUs. The EPK identifies the firmware version that the A2L file belongs to. Enter it if you want one ECU to hold the memory addresses of more than one firmware version. Otherwise, leave it blank.

If you import into an ECU that already has memory data and leave **EPK value** blank, Vehicle Spy asks how to merge the old and new items before it imports the file.
