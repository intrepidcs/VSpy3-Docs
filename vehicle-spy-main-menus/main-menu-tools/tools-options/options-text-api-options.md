# Options: Text API Options

The [Tools](../) -> [Options](./) -> Text API tab (Figure 1) configures different ports to "talk to" Vehicle Spy. [Text API](../../../vehicle-network-interface-hardware/vehicle-spy-text-api/) is a method of sending text strings to Vehicle Spy to request or send information.

![Figure 1: Text API options.](../../../.gitbook/assets/textAPImainpic.gif)

### Local Server

Use these settings to let other programs or computers send Text API commands to this copy of Vehicle Spy. All of them are off by default. Restart Vehicle Spy after you change any Local Server setting.

* **Enable TCP/IP** - accepts commands over TCP/IP on the **Listening Port**. The default port is 8000.
* **Enable COM Port Server 1**, **2**, and **3** - accept commands on up to three serial ports. For each one, select the **Comm Port** and **Baud Rate** from the lists.
* **Use Modem** - turn this on if a modem is connected to that serial port.

### Remote Servers

Remote server changes do not need a restart. Use these settings to list other computers or copies of Vehicle Spy that this copy can send Text API commands to. A server in this list can be selected as the **Remote Server** in the [Text API function block command](../../main-menu-scripting-and-automation/function-blocks/function-blocks-types/script-type-function-block-commands/script-type-function-block-command-text-api.md).

To add a remote server:

1. Enter a friendly name in **Description**.
2. Set **Comm Type** to **TCP/IP** or **RS-232**.
3. For TCP/IP, enter the **TCP/IP Address or Computer Name** and the **Port Number**. To pick from computers on your network, select **Load Network Computers...** in the address list, and then open the list again. A computer picked from the list always uses port 8000. To use a different port, type the computer name instead.\
   For RS-232, select the **Comm Port** and **Baud Rate**.
4. Click **Add >>**. The server appears in the list on the right.

To remove one server, select it in the list and click **Remove**. To remove all of them, click **Clear**.
