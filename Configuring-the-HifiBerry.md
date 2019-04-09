In order to use the HifiBerry, you will need to modify the `/boot/config` file.

ssh into your device and type `sudo nano /boot/config.txt`. Details on how to ssh into your device are found at [Logging into the device via SSH](Logging-into-the-device-via-SSH).

Comment out the line `dtparam=audio=on` by placing a `#` character in front of it. Then add the line `dtoverlay=hifiberry-dac`. The modified lines should look as follows.

    #dtparam=audio=on
    dtoverlay=hifiberry-dac

Reboot your device by typing `sudo reboot`.  When your Pi restarts, you should hear three beeps come from the speakers connected to the HifiBerry

Various HifiBerry devices have different parameters for the `/boot/config` file. See the following URL

[https://www.hifiberry.com/build/documentation/configuring-linux-3-18-x/](https://www.hifiberry.com/build/documentation/configuring-linux-3-18-x/)