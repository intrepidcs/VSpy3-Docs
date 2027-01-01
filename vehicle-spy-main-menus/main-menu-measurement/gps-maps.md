# GPS Maps

**GPS Maps** shows Global Positioning System data on a map overlay in real-time or from previously logged data. The GPS data can come from ICS logger hardware, from a GPS receiver, or from in-vehicle network messages sent by an ECU. GPS Maps is opened from the [Measurement](./) main menu. It needs a Professional license.

Note: GPS Maps requires an active internet connection to load the map. **Offline Timeout** is shown while the map cannot be loaded.

Follow these general steps to use GPS Maps in Vehicle Spy:

1. Setup the GPS Maps lat/long inputs to match the source of GPS data.
2. Take Vehicle Spy [online](../../basic-operation-of-vehicle-spy/running-and-stopping.md) with ICS hardware to see data in real-time...\
   ...OR online in simulation mode with a previously saved buffer file to replay it at different speeds.\
   ...OR stay offline and open a buffer file in the [Messages view](../main-menu-spy-networks/messages-view/). The map shows the route in the file. Select a message to move the marker to the position at that time.

### Use the Map

A marker shows the GPS position. The map moves to keep the marker in view. Click and drag on the map to move it around and use the mouse wheel to zoom in and out.

**Lat** and **Long** show the latitude and longitude (in degrees) of the marker.

**Valid** or **Not Valid** next to them shows the state of the GPS data. It depends upon the result of an optional expression set up for the GPS data source. GPS Maps updates the display only if it shows **Valid**.

Turn on **Tracking** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)) to draw a line along the route. Vehicle Spy adds a point to the line at the **GPS update rate** that you choose in the setup. Turning **Tracking** off or starting Vehicle Spy again clears the line.

![Figure 1: GPS Maps shows GPS position data in real-time or from previously saved buffer files.](../../.gitbook/assets/GPSMaps.gif)

### Set Up the GPS Data Source

Click **Setup Lat/Long Source** (Figure 1:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)) to open the setup (Figure 2) and match the input expressions to one of these types of GPS data sources:

* ICS logger
* GPS receiver
* Vehicle ECU

The setup also has these settings:

* **GPS update rate (ms)** - how often a point is added to the tracking line, and how often position messages are sent to the neoVI network.
* **Marker URL** - the web address (http or https) of a picture to use as the marker. Leave it empty for the default marker.

Click **Close** to go back to the map.

![Figure 2: The GPS Maps input expressions must be setup to match the GPS data source to work correctly.](../../.gitbook/assets/GPSMapsSetup.gif)

### GPS Data Source = neoVI GPS (ICS Logger)

Some ICS loggers have a GPS receiver that can log GPS data to a virtual "neoVI" network. The messages and their signals are predefined in Vehicle Spy's Messages Editor, Database view, neoVI network with ArbIDs $110 to $116. Click **Load Expressions for neoVI GPS** (Figure 2:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif)) to set the input expressions for GPS Maps to match the neoVI network database signals.

On a related note, ICS logger GPS reporting at a 255 ms periodic rate can be enabled using either of these methods:

* VSpy [Setup Hardware](../../basic-operation-of-vehicle-spy/menus-and-buttons.md), neoVI Explorer Connect, MISC IO, set **Report GPS Coordinates** = ON, Write Settings. (Figure 3:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smOne.gif))
* CoreMini function block script, Set Value command, Expression Builder, Misc/GPS, set **GPS Enable** = 1.

![Figure 3: Use neoVI Explorer to enable GPS reporting on ICS loggers.](../../.gitbook/assets/GPSneoVIExplorerReportGPSCoordinates.gif)

### GPS Data Source = Connected GPS (GPS Receiver)

Vehicle Spy can acquire data directly from a GPS receiver connected to a PC serial communications port. The link is setup on the Tools -> Options -> [GPS](../main-menu-tools/tools-options/options-gps-setup.md) tab. The GPS data is available in the [Expression Builder](../../shared-features-in-vehicle-spy/shared-features-expression-builder.md) under Misc/GPS. Click **Load Expressions for Connected GPS** (Figure 2:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smTwo.gif)) to set the input expressions for GPS Maps to match the Expression Builder Misc/GPS signals.

### GPS Data Source = Custom Expressions (Vehicle ECU)

Many vehicles have an ECU transmitting GPS data across in-vehicle networks to other ECUs. Vehicle Spy can monitor the in-vehicle networks, decode the GPS messages from the ECU, and display the data on GPS Maps.

The GPS messages and their signals must first be defined in Vehicle Spy's [Messages Editor](../main-menu-spy-networks/message-editor/) Receive or Database views. Once defined, the GPS signals can then be assigned to the **Latitude expression** and **Longitude expression** by clicking their **fx button** (Figure 2:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smThree.gif)) and using the [Expression Builder](../../shared-features-in-vehicle-spy/shared-features-expression-builder.md). (Figure 4)

The **Optional latitude and longitude valid expression** is meant for handling the validity of GPS data which can suffer due to weather, long tunnels, poor connections, etc. The expression can be anything made with the Expression Builder, but it has the following impacts depending upon its result:

* Result 1 = GPS Maps updates lat/long values and shows **Valid**.
* Any other result = GPS Maps freezes on last lat/long values used and shows **Not Valid**.
* No expression = GPS Maps updates lat/long values and shows **Valid**. Click **Clear Valid Expression to Disable** to remove the expression.

![Figure 4: Use the Expression Builder to assign Rx or Database GPS signals to the GPS Maps expressions.](../../.gitbook/assets/GPSExpressionBuilderexample.gif)

### Send GPS Maps Data to the neoVI Network (Optional)

If the GPS data source\* is a GPS Receiver or Vehicle ECU then GPS Maps can gate the GPS data to the neoVI network by transmitting database GPS messages $110 to $112. To enable the feature, set the checkbox ON for **Add position message to message traffic on neoVI network**. (Figure 2:![](https://cdn.intrepidcs.net/support/VehicleSpy/assets/smFour.gif)) Select a **GPS update rate (ms)** to set the periodic rate of the neoVI network messages. If **Add message on change only** is enabled then the messages are sent only when the data differs from the previous transmission.

\*Note: Do NOT use this feature if the GPS data source is an ICS logger; it uses the neoVI network as an INPUT to GPS Maps.
