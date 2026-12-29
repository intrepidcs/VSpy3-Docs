# Collections and Methods: Ethernet DAQ Method

In [VehicleScape DAQ](../../), the **Ethernet 03 / Filter Setup** area of the [Standalone Logging](../) tab allows you to log data using the Ethernet DAQ port on supported Intrepid neoVI hardware. The setting applies to the whole DAQ setup, not to a single [collection](./). To keep this data out of a Message Capture collection, check **Exclude Ethernet 03** in that collection.

Select one of the tabs in this area to choose what to log: **Video**, **Harman Trace**, **Raw MAC**, **DLT**, **UDP**, **AE** or **DLT + Video**. The options change depending on which tab is chosen. Select **Disabled** if you do not want to log anything from the Ethernet 03 port. Each choice is described below.

Note that the [Status Reporting](../standalone-logging-status-reporting.md), [Power Management](../standalone-logging-power-management.md) and [Generation Options](../standalone-logging-generation-options.md) sections in the bottom half of the Standalone Logging Tab also apply to the whole DAQ setup, whichever method its collections use ([Message Capture](collections-and-methods-message-capture-method/), [Bus Query](collections-and-methods-bus-query-method.md), [Histogram](collections-and-methods-histogram-method.md) or Memory Dump).

### Video Submethod Options

This submethod is used when connecting IP cameras to the Ethernet DAQ port of supported Intrepid hardware. When selected, three options appear as shown in Figure 1.

![Figure 1: Ethernet DAQ options for the Video submethod.](../../../../../.gitbook/assets/spyvssal_ethernetdaq_video.gif)

### Camera

The camera series that is connected: **P12 Series** or **F Series**.

### Frames Per Second

The sampling rate for the video: how many frames are captured per second. You can select any value from 1 to 30. The default is 15.

### Resolution

The pixel resolution for the capture. Valid options are based on hardware, and listed in the table below:

| DEVICE       | 360p | 480p | 720p | 1080p          |
| ------------ | ---- | ---- | ---- | -------------- |
| neoVI ION    | x    | x    | x    | Not Supported1 |
| neoVI PLASMA | x    | x    | x    | Not Supported1 |
| RAD-Galaxy   | x    | x    | x    | x              |
| RAD-GigaLog  | x    | x    | x    | x              |
| RAD-GigaStar | x    | x    | x    | x              |

1If selected, device will fall back to 720p. (FIRE2 VNET, FlexRay VNETZ only. FIRE VNET EP will fall back to 480p).

### Harman Trace Submethod Options

This submethod is used to support Harman's Data Logging and Trace, with the Harman DLT port connected to the Intrepid device's Ethernet DAQ port. For this submethod there are three options as shown in Figure 2.

![Figure 2: Ethernet DAQ options for the Harman Trace submethod.](../../../../../.gitbook/assets/spyvssal_ethernetdaq_harmantrace.gif)

### Target IP and Port

The target IP address and port for the TCP/IP socket connection.

### Debug Level

The debug level, from 0 to 3. The default is 2.

### Raw MAC Submethod Options

With this submethod the Intrepid hardware simply logs all raw data coming into the part. There is one option here, seen in Figure 3.

![Figure 3: Ethernet DAQ options for the Raw MAC submethod.](../../../../../.gitbook/assets/spyvssal_ethernetdaq_rawmac.gif)

### Enable IPv4 Filter

Check the box here to turn on IPv4 filtering during data collection.

### DLT Submethod Options

Select this option for DLT logging. The options are shown in Figure 4.

![Figure 4: Ethernet DAQ options for the DLT submethod.](../../../../../.gitbook/assets/spyvssal_ethernetdaq_dlt.gif)

### Target IP and Port

The target IP address and port for the TCP/IP socket connection.

### Logger IP

The IP address that the logger uses for the connection. Leave it empty to let the logger choose the address automatically.

### Use FIRE2 VNET Ethernet

Check this box to use the Ethernet port of a FIRE2 VNET for DLT instead of the Ethernet DAQ port.

### UDP Submethod Options

Select this option for logging using a UDP connection. The relevant options are shown in Figure 5.

![Figure 5: Ethernet DAQ options for the UDP submethod.](../../../../../.gitbook/assets/spyvssal_ethernetdaq_udp.gif)

### Device IP and Ports

The IP address of the connected device and the ports it is using. To add a port, enter its number and click **+**. To remove one, select it in the list and click **-**. You can add up to eight ports.

### Enable Multicast / Multicast IP

Check the box to turn on multicast support, and then enter the associated multicast IP address.

### AE Submethod Options

With this submethod you can filter Ethernet frames by their EtherType. Check **Enable EtherType Filter**, and then select the type from the **EtherType (Hex)** list: IPv4, ARP, VLAN, IPv6 or PTP.

### DLT + Video Submethod Options

This submethod logs DLT and video at the same time. It is supported only for the FIRE2 VNET. The PLASMA or ION DAQ port is used for video, and the VNET's Ethernet port is used for DLT.

Set the options on the **DLT** and **Video** tabs first. Then return to the **DLT + Video** tab before you generate the script. The tab shows a summary of both.
