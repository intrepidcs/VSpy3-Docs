# Utilities: CoreMini Advanced Settings

The **Advanced Settings**, **User Files**, and **Security Settings** tabs of the [CoreMini Console](./) hold extra settings for CoreMini scripts. The default settings are recommended for best performance.

### Advanced Settings

![Figure 1: The Advanced Settings tab.](../../../.gitbook/assets/spyCoreMiniAdvSett.gif)

* **Reserved memory for J1939 Transport Protocol** - the number of bytes reserved for assembling long J1939 messages, such as BAM messages. The default is 1024.
* **Optimization Level** - removes parts of the setup that the script does not use, such as extra application signals. Select **Off**, **On**, or **On - Use Flash**. The default is **On - Use Flash**.
* **Read Data Step: Max Values Per File Line** - the largest number of values that a script can read from one line of a data file. Select 6 or 3. The default is 6.
* **Allow device to sleep when USB is connected** - lets the script put the device to sleep while a USB cable is connected. Off by default.
* **Num Records Persistent Logging** - the number of records that the SD card keeps for data that is logged with the **Make logged data persistent** option. The default is 2000.
* **Retain Old Data** - keeps the data that is already on the SD card when you send a new script. On by default. While this is on, the script can use only one [partition](utilities-coremini-partitions.md), and **Run After Download** is always on. Some devices cannot keep old data. Data also cannot be kept if the old or the new script is encrypted. In that case, Vehicle Spy asks you to type YES before it overwrites the data.
* **Enforce ION Compatibility** - checks the script against the script size and capture limits of neoVI ION, even if a different device is connected. Off by default.

### User Files

User files are stored on the SD card together with the script. They can be any files that you want to keep with the logged data, such as a database. The files are extracted along with the logged data. Only one database file (.vsdb or .vsdb.zip) is allowed.

To add files, turn on **Enable Storing User Files**, and then click **Add File**. This needs a device with an SD card.

### Security Settings

Turn on **Enable Encryption** to encrypt the data that the script logs. This works with neoVI FIRE 2, neoVI FIRE 3, neoVI RED 2, and neoVI Connect. Other devices ignore this setting.

When the script compiles while one of these devices is connected, Vehicle Spy asks you to create a password. The password is not saved in the setup. Keep it in a safe place, because you need it to extract the data. A script with encryption can be stored only on the SD card or EMMC.
