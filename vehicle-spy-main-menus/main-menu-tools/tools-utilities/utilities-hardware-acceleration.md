# Utilities: Hardware Acceleration

Hardware Acceleration runs [function block scripts](../../main-menu-scripting-and-automation/function-blocks/function-blocks-types/script-type-function-block.md) inside the ICS hardware as CoreMini, instead of on the PC. This makes the timing of periodic transmit messages more accurate, and you do not need to use the [CoreMini Console](../utilities-coremini-console/).

### Before You Start

You need one of these devices, connected to the PC, with an SD card installed:

* neoVI PLASMA or neoVI ION
* neoVI FIRE 2 or neoVI FIRE 3
* neoVI RED 2
* neoVI CONNECT

If more than one device is connected, Vehicle Spy uses only the first one, even if it does not support Hardware Acceleration.

**Important:** Hardware Acceleration replaces the CoreMini script that is stored on the SD card. The script is cleared again when Vehicle Spy goes offline.

### Use Hardware Acceleration

1. On the [Tools -> Options -> Spy Networks tab](../tools-options/options-spy-networks-tab/), turn on **Enable Hardware Acceleration**.
2. On the [Start tab](../../main-menu-scripting-and-automation/function-blocks/function-block-start-tab.md) of each script that you want to accelerate, turn on **Enable Hardware Acceleration**. The script can use only steps that CoreMini supports.
3. Take Vehicle Spy [online](../../../basic-operation-of-vehicle-spy/running-and-stopping.md) in transmit mode.

The scripts are then sent to the hardware and run there. If they cannot be sent, they run on the PC instead. Check the [Problem Log](../tools-problem-log.md) for the reason. If there is no message, make sure that the first device is one of the devices listed above.

If a CoreMini script is already running in the hardware, Vehicle Spy asks whether to clear it:

* **Yes** - clears it. Your scripts run on the PC this time. Go offline and online again to use Hardware Acceleration.
* **No** - replaces it with the accelerated scripts.

Both choices remove the script that was there.

### Check the Status

While Vehicle Spy is online, the status next to the start/stop button shows **Online (HA CoreMini)** when Hardware Acceleration is running.

To see which function blocks are included, select [Tools](../) -> [Utilities](./) -> Hardware Acceleration while Vehicle Spy is online (Figure 1). **Status/Error** shows:

* **Compiled successfully** - the function block was accepted for Hardware Acceleration. This does not confirm that it was sent to the hardware.
* **Not enabled in Start Tab** or **Hardware acceleration disabled** - Hardware Acceleration is off on the Start tab of the function block.

Click **Update** at the bottom of the view to refresh the list.

![Figure 1: Use the Hardware Acceleration view to see which function blocks have it enabled.](../../../.gitbook/assets/spyHWAccel.gif)
