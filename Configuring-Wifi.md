
### Changing the WiFi configuration
You can change the WiFi configuration by copying a file directly to your SD card or by first connecting via Ethernet and using SSH.
 
### Changing WiFi by writing to the SD Card
The easiest way to set WiFi on your Pi when first flashing 

### Changing WiFi via SSH
You will first need to connect to your device using Ethernet.

If you are using Windows, we recommend that you install Git For Windows (https://gitforwindows.org/) as this will give you all the SSH functionality required to communicate with the PI.  

You can change the wireless setting manually or with a script. The advantage of using the script is that you can quickly and easily change the configuration of multiple devices without having to edit the configuration file on each device manually.

### Changing the settings via a script.

First you need to start the script. The two sections show starting the script on a Mac and on Windows. After this, we will show you how to send the new configuration.

### Start script on a Macintosh

If you are using a Mac, right click on the file _upload-network.command_ in the _config_ folder from the IntelliJ IDE and click _Reveal in Finder_.

[[images/setup/ethernet/mac-script-1.png|Mac Script 1]]

The file should be displayed. 

[[images/setup/ethernet/mac-script-2.png|Mac Script 2]]

If you double click the file, the script should start.

[[images/setup/ethernet/mac-script-3.png|Mac Script 3]]


### Start Script on Windows
First, right click on the _config_ folder in the IntelliJ IDE and select _Show in Explorer_.

[[images/setup/ethernet/connect-git-1.png|Git 1]]

Next, right click on _config_ in Explorer and click _Git Bash Here_.

[[images/setup/ethernet/connect-git-2.png|Git 2]]

A Bash terminal will be loaded. At the command prompt, type `./upload-network.sh` and press _Enter_.

[[images/setup/ethernet/connect-git-3.png|Git 3]]

The script will start.

[[images/setup/ethernet/connect-git-4.png|Git 4]]

### Entering script variables.
During the script, you will be prompted to enter the _Device Name_, the _Wireless Network Name_ and the _Wireless Network Password_.

When prompted to enter the Device Name, right click on the _B_ button in IntelliJ for the device, which will display a context menu. Click the _Copy XXX.XXX.XXX.XXX to clipboard_ menu item (note that the value XXX.XXX.XXX.XXX will be the address detected).

[[images/setup/ethernet/network-1.png|Network 1]]

Paste this value into the script and press _Enter_.

[[images/setup/ethernet/network-2.png|Network 2]]

Next, you will be prompted for the _Wireless Network Name_. Enter the name of your network.

[[images/setup/ethernet/network-3.png|Network 3]]

Next, you will be prompted for the _Wireless Network Password_. Enter the password of your network.

[[images/setup/ethernet/network-4.png|Network 4]]

The script will start a secure file transfer to change the settings on your device. This will require that you enter the password of your Raspberry PI. These are configured by default with the password of _raspberry_.

[[images/setup/ethernet/network-5.png|Network 5]]


After the file transfer is complete, you will be prompted to enter the device password again. Use the default password of _raspberry_.

[[images/setup/ethernet/network-6.png|Network 6]]

Your device will now automatically try to connect to the network without you even requiring to reboot the device.  

You will then be prompted as to whether you would like to send the same wireless network settings to another device.
[[images/setup/ethernet/network-7.png|Network 7]]

If you enter _Y_, you will be prompted for the device name of the next device you want to program. Simply plug the next PI you want to program into your Ethernet network and it will appear in IntelliJ. Simply copy the name as previously to the clipboard and paste into the script. You will not need to enter the network details again.


### Changing the settings Manually
Right click on one of the grey buttons and a popup menu will appear. Select the _Copy SSH hb-xxxxx to clipboard_ menu item. Note that the name of the device may be different. The SSH command has just been pasted to the clipboard.

[[images/setup/ethernet/connect-2.png|Connect PI 2]]

If you are using a Mac, open a terminal window and paste the clipboard to the screen. If you are using Windows, run Git Bash and paste. The command will be pasted on your screen. Note that the numbers after _pi_ will be different.

[[images/setup/ethernet/connect-3.png|Connect PI 3]]

When prompted for a password, enter raspberry. You should then be logged into the device.

[[images/setup/ethernet/connect-4.png|Connect PI 4]]

If you are editing the settings directly, using a screen and keyboard, log in when prompted with username pi and password raspberry.
 
Once you are logged into the device, type `sudo pico /etc/network/interfaces`.

This will give you an editor that allows you to edit your network interfaces configuration. The file should look like this:

    auto lo
    
    iface lo inet loopback
    iface eth0 inet dhcp 
     
    allow-hotplug wlan0 
    auto wlan0
   
    iface wlan0 inet dhcp
    wpa-ssid "PINet"
    wpa-psk "happybrackets"


[[images/setup/ethernet/connect-5.png|Connect PI 5]]

You can then edit the entries for wpa-ssid and wpa-psk accordingly. To save your changes, enter `control-x`, then press 'y' to confirm, and hit return. Restart the device without any wired network connection.

### Connect to your device by changing WiFi router settings

The device disk-image that is distributed is set up to default to the WiFi network "PINet" with password "happybrackets". To change this configuration might require you to use the device with a screen and keyboard OR connect using Ethernet. 

Alternatively, you could just create this network configuration on your phone (personal hotspot) or on a regular WiFi router by changing the WiFi network settings. The devices will then all connect to this network automatically if the SSID is "PINet" with password "happybrackets". 

NOTE ABOUT PHONES: If you are using an Android phone to connect to your Pi using a personal hotspot most of them will allow you to set both the SSID and password (some will give more options than others). If you are using an **iOS phone** with a personal hotspot, however, you can change the password, but will **not** be allowed to edit the SSID on the phone itself. You will need to change the whole name of the phone using iTunes. Once you do this, however, you should be able to use your iOS phone to act as a WiFi router to connect to your Pi. 