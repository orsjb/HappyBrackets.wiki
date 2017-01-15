### My device is on and I think it is connected to the network but I can't see it in the HappyBrackets plugin.

First quick check: make sure you have your computer connected to the correct WiFi network, and *not* connected to any other wired networks. Then restart IntelliJ and reopen the plugin. Also restart the device.

If you are on a Mac or Windows/Linux machine which has zeroconf, then the first thing to check is if your device is actually appearing on the network. On a Mac you can look under Network (from the Go menu). The device name will be something like hb-0a959c1b3c59. If you can't see it, you can also try to log into your WiFi router and see if it has a connection to your device (instructions vary for different routers, but try entering 192.168.1.1 in a browser window, this will often open up a control panel for your router). This will give you the device's name and also its IP address. If you can't see the device at all then you should go back to the instructions for connecting the device to the correct WiFi network. If you can see the device, then you should follow the instructions below for checking the error output on the device. 

### My device is not making any sound.

The device should make 3 bleeps when it has booted up. This can take a minute or longer, so give it plenty of time. If there is no sound, check your speakers or headphones work (plug them into something else). If still no sound, follow the instructions below for logging into and checking the error output on the device.

### I can send commands to the device but not code.

If you can send commands to the device, for example the "bleep" command by clicking on the `B` button for the device, but any code you send doesn't seem to run, you might need to check that the `encryptionKey` parameter in the configuration files for the controller and the device match. If this doesn't help, see [Logging in and checking the error output](#logging-in-and-checking-the-error-output).

### I can't run a specific piece of code.

By this you mean: I can run one of the example pieces of code, and I can hear sound (if not see above), but I can't run *this specific* bit of code. It's time to get debugging. 

### Logging in and checking the error output.

If you cannot determine why something is not working you may need to get the debug output from the device. This output will tell you a bit about what is going wrong. You may need to post this output to the forum to get help.

There are two ways of getting debug output from a device: using the Debug panel in the IntelliJ Plugin (easiest), and logging into the device from the command line (harder but more reliable in some circumstances). 

#### Using the Debug panel in the IntelliJ Plugin

Usage of the Debug panel is described on the page [Using the HappyBrackets IntelliJ Plugin](Using-the-HappyBrackets-IntelliJ-Plugin#getting-debugging-info)

#### Logging into the device from the command line

This assumes you know your device's name or IP address. See above. 

To remotely log into your device, call `ssh pi@hb-0a959c1b3c59.local`. The bit hb-0a959c1b3c59 will be different for your device. If you know the device's IP address, but not its name, try `ssh pi@192.168.1.3`, replacing 192.168.1.3 with the devices' IP address. (If you're really stumped finding the device on the network you could try 192.168.1.x, where x is 1, then 2, then 3, then 4, etc.). The password is raspberry.

OK. Hopefully you're logged in now. Call `sudo killall java`. This means that if java is running (it should be) then you will kill it. Then call `cd HappyBrackets`. This moves you into the HappyBrackets directory (if there is no directory then you don't have HappyBrackets installed. Then call `java -jar HB.jar`. This will re-run the HappyBrackets device program and keep it running in the terminal window where the debug output will be displayed.