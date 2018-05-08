**P**= Plugin. Only specific to plugin

**D** = Device. Only specific to Device

**PD** - Both plugin and Device


# History

## V 2.2.1
Made ramdisk load when running script
Added Maximum number of lines for log to prevent log sender crashing
Using version of runtime when installing via script
Prevented automatic display of controls when downloading new composition with controls

## V 2.2.0 (PU)
Added Beads 1.04 - Added default hb.ac to constructors in beads. No longer necessary to add hb.ac as a parameter to create bead object
Added update Developer kit commands
Added ability for default passwords on Mac for scripts


## V 2.1.3 (PU)
Added -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no to prevent ssh fingerprint warnings when communicating with device on local network 
This has also been added to the update jar and send audio scripts

## V 2.1.2 (PD)
Changed network to use etc/wpa_supplicant/wpa_supplicant.conf instead of /etc/network/interfaces
Added Ram Disk for log. Log now appears in /user/pi/HappyBrackets/ramfs/stdout instead of /user/pi/HappyBrackets/stdout
Removed network-monitor as it was fatal on latest Raspbian version 
Added SamplPitchShift example


## V 2.1.0 (PD)
Replaced accelerometerSensor and gyroscopeSensor live templates so they generated new AccelerometerListener and GyroscopeListener classes
Fixed IDE error caused in Menu
Added update-device scripts to easily allow updating HB.jar to new version

## V 2.0.3 (PD)
Added Scale Function utility to sensor to enable simple scaling of sensor values (PD)

Caused simulated values send immediately (P)

## V 2.0.2 (P)
Added ability to set wireless network settings with a script (P)

Added ability to send classes to device from context menu (P)

Changed config path so we use build/production/$PROJECT_NAME (P)

Changed display of simulated inputs from "Debug" to "Simulator" (P)

## V 2.0.1 (PD)
Corrected run script so program error (eg e.printStackTrace) is written to log (D) - note that an upgraded flash would be required

Added project aware example menus (P)

V 2.0.0
Major release.  