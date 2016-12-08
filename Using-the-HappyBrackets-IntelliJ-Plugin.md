Note: the plugin has gone through a number of revisions since the instructional videos were produced, see [Changes to IntelliJ Plugin since videos were produced](Changes-to-IntelliJ-Plugin-since-videos-were-produced) for an overview of these changes.

## Installing the Plugin ##

First make sure that you have IntelliJ IDEA installed and have downloaded the HappyBrackets Developer Kit, see [Getting Started](Getting-Started) if not.

The plugin file is included in the HappyBrackets Developer Kit. To install it:

1. Open IntelliJ.
2. Open the *File* menu and select *Settings* (on Windows and Linux) or *Preferences* (on Mac).
3. Click on *Plugins*.
4. Click the *Install plugin from disk...* button.
5. Navigate to where you downloaded the HappyBrackets Developer Kit and select the file *HappyBrackets_IntelliJ_Plugin.zip*.
6. Click the *Restart IntelliJ IDEA* button.

## Opening the Plugin ##

To open and start the plugin click on the *HappyBrackets* button in the sidebar in IntelliJ.

If you do not see it in the sidebar it can be opened from the menus: *View > Tool Windows > HappyBrackets*.

## Setup Basics ##

**[TODO what goes here, if anything?]**

## The Device Strip ##

All currently connected devices are listed in the *Devices* panel. Each device listing, or strip, contains the following elements:
* The name of the device, this is usually the host name of the device, in the top left.
* The current status of the device if an error has occurred, or the ID for the device, in the top right.
* **R** Reset, a button to reset the HappyBrackets software on the device to its initial state (as when the device was first turned on).
* **RS** Reset Sounding, this is the same as *Reset* except that any sound that is currently playing will finish playing.
* **CS** Clear Sound, a button to immediately stop all sound currently playing on the device.
* **B** Bleep, a button to tell the device to emit a "bleep" sound, used to test the device.
* Four checkboxes to specify groupings of devices, see [Device Groups](#device-groups).
* A slider to control the gain or volume of the device.

To select a device - for example to send code or a command to that device - click anywhere in the device strip that's not a button, checkbox, etc. 

Devices may be assigned IDs in the Known Devices panel, see [Editing the Known-Devices List](#editing-the-known-devices-list). A device's ID may be used in the code sent to a device to determine which device it is running on.

## Device Groups ##

Devices can be grouped together, this allows sending code and commands to a specific set of devices. Up to four groups may be created. Each device listed in the *Devices* panel has four checkboxes, corresponding to the four possible groups, *1*, *2*, *3* and *4*. To add a device to a group click the checkbox for that group on the device.

## Global Commands ##

Global commands are commands to manage all devices at once. A global command is sent to all connected devices. The available global commands are:
* **Reboot** Tells all devices to restart. This has the same effect as turning the devices off and on.
* **Shutdown** Tells all devices to completely turn off.
* **Reset** Tells the HappyBrackets software on all devices to reset itself to the initial state (as when the device was first turned on).
* **Reset Sounding** This is the same as *Reset* except that any sound that is currently playing will finish playing.
* **Clear Sound** This immediately stops all sounds currently playing on all devices.

## Sending Code ##

To send code to the devices, select the class containing the code from the drop-down box under *Send Composition*. Then click the *All* button to send the code to all devices, the *Selected* button to send to the currently selected device, or *1*, *2*, *3* or *4* to send to devices in the corresponding group. 

For more information on creating classes suitable for sending see [Sending HB Actions](Sending-HB-Actions).

If you cannot find the class you want to send click the *Refresh* button under *Composition folder*. If you can still not see it, make sure the correct composition folder is selected; you can change it by clicking the *Change* button. The composition folder should generally be the *build* folder for your IntelliJ project, containing the *.class* files.

## Sending OSC Commands ##

Custom OSC commands can be sent to connected devices. To send commands first enter one or more commands in the text box under *Send Custom Command*, separating multiple commands with semicolons (;). Then click the *All* button to send to all devices, the *Selected* button to send to the currently selected device, or *1*, *2*, *3* or *4* to send to devices in the corresponding group.

## Getting Debugging Info ##

The *Debug* panel may be used to retrieve log messages from connected devices in order to debug problems with the device.

To retrieve the log for a device click the *Start device logging* button and then click on the device in the *Devices* list. If the device's log contains any messages they will be displayed in the text area. As messages are added to a device's log file they will appear in the text area. Note that typically only errors are recorded in a devices log file so it is not unusual for it to be empty.

To start retrieving the log for another device click on that device in the *Devices* list. To stop retrieving logs from devices click *Stop device logging*.

## Editing the Known-Devices List ##

Devices may be assigned numerical IDs. A device's ID may be used in the code sent to a device to determine which device it is running on.

The format for known device entries is:

`device_name id`

One entry per line. `device_name` should be the name shown for the device in the *Devices* list and `id` should be a unique integer.

Once you have finished editing the list of known devices click the *Apply* button to assign the new IDs to the connected devices.

If you want to keep a set of known devices to use later in a future session then you can save it to a file by clicking the *Save* button. 

To load a previously saved set of known devices click the *Load* button. 

To reset the set of known devices to the previously saved or loaded set click the *Reset* button. 

Note that once a set of known devices has been loaded or saved that set will be loaded automatically the next time the plugin is started.

## Editing the Configuration ##

The configuration settings may be changed in the *Configuration* panel. For information on the format and parameters see [Configuring HappyBrackets](Configuring-HappyBrackets).

Once you have finished editing the configuration click the *Apply* button to apply it. 

If you want to keep a configuration to use later in a future session then you can save it to a file by clicking the *Save* button. To load a previously saved configuration click the *Load* button.

To reset the configuration to the previously saved or loaded configuration click the *Reset* button. 

Note that once a configuration has been loaded or saved it will be loaded automatically the next time the plugin is started.

## Troubleshooting ##

**[TODO remove this, in favour of the Troubleshooting page?]**
* Can't see device
* Can't find compiled files