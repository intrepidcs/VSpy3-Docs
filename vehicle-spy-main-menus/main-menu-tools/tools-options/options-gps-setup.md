# Options: GPS Setup

![Figure 1: A GPS receiver (Garmin GPS-II+)](../../../.gitbook/assets/spyGPS.jpg)

Vehicle Spy can acquire data from a GPS (Global Positioning System) receiver (Figure 1). This is set up on the GPS tab of the Vehicle Spy Setup dialog (Figure 2). Open the dialog by clicking Tools-> [Options](./).

![Figure 2: Use the GPS tab to set up a serial GPS receiver.](../../../.gitbook/assets/spyGPSSetup.gif)

### Connect the Receiver

1. Turn on **Use GPS hardware**.
2. In **GPS Comm Port**, type the number of the serial port that the receiver uses. For example, type 3 for COM3.
3. In **Baud rate**, type the baud rate of the receiver. The default is 4800.
4. Click **OK**, and then go [online](../../../basic-operation-of-vehicle-spy/running-and-stopping.md).

If Vehicle Spy cannot open the port, a message appears in the [Problem Log](../tools-problem-log.md).

Vehicle Spy supports GPS receivers with an NMEA-0183 output that is accessible over a Comm port. It reads sentences that start with $GP (GPRMC, GPGGA, GPGSV, and GPGSA) and the Garmin altitude sentence, PGRMZ.

### Use the GPS Data

The data received by the GPS unit is available in the [Expression Builder](../../../shared-features-in-vehicle-spy/shared-features-expression-builder.md) under "[Misc](../../../shared-features-in-vehicle-spy/shared-features-expression-builder.md#misc-data-items)". The items include GPS Latitude, Longitude, Altitude, Speed, and Valid.

* The latitude and longitude are always reported in degrees.
* **Speed Units** sets the units of GPS Speed. The default is KPH.
* **Altitude Units** sets the units of GPS Altitude. The default is meters.

To see the position on a map, use [GPS Maps](../../main-menu-measurement/gps-maps.md).

### Show the Position in Messages View

GPS Maps can also add the latitude, longitude, and valid flag to [Messages view](../../main-menu-spy-networks/messages-view/) as messages on the neoVI network. To do this, turn on **Add position message to message traffic on neoVI network** in GPS Maps. See [Send GPS Maps Data to the neoVI Network](../../main-menu-measurement/gps-maps.md#send-gps-maps-data-to-the-neovi-network-optional).

By default, Vehicle Spy checks the position once per interval and adds the messages only if the position or valid flag has changed. Turn on **Update Periodically** to add them at every interval. The value next to it is the interval in milliseconds. The default is 1000. GPS Maps uses the same two settings, so a change in one place also changes the other.
