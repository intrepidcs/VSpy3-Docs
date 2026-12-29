# Multimedia: Joystick Setup

A joystick can be used to trigger events, send messages, simulate analog or digital IO, and trigger data captures.

Joysticks are enabled on the Tools->[Options](../)->[Multimedia](./) tab. To enable a joystick, first make sure that the **Use Joystick** checkbox is checked as shown in Figure 1. Next, use the **Joystick** pulldown field to select **Autodetect** if you have only one joystick connected. If multiple joysticks are connected, use the pulldown field to select which joystick will have input into Vehicle Spy. Changes are used the next time you go online.

Vehicle Spy supports joysticks and gamepads with up to six analog axes and ten buttons. Any extra axes or buttons are ignored. Other controls, such as a D-pad or slider, are also ignored. Joystick values can be accessed in the [Expression Builder](../../../../shared-features-in-vehicle-spy/shared-features-expression-builder.md) as [Misc data items](../../../../shared-features-in-vehicle-spy/shared-features-expression-builder.md#misc-data-items) and can be applied to almost any expression:

* **Axes** - Joystick X, Y, Z, R, U, and V. Each value ranges from 0 to 65535. If the joystick does not have an axis, its value is 32767 (center). All axes read 0 until Vehicle Spy receives data from a joystick.
* **Buttons** - Joy Button 1 to Joy Button 10. The value is 1 while the button is pressed, and 0 when it is not.

![Figure 1: Use the Multimedia tab to enable a joystick.](../../../../.gitbook/assets/Joystick.gif)
