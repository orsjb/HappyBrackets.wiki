# Setting up your Raspberry Pi(s)

There are two parts to setting up your Raspberry Pi: 
1. install the software on the SD card, then
2. make sure that your Raspberry Pi can connect to the network.

## Install software by flashing entire SD Card image
### Download Raspberry PI Image
Download our ready made [HappyBrackets PI Disk Image](http://www.happybrackets.net/downloads/happy-brackets-image.php)

Unzip the file so it will have an _.img_ extension.

### Flash the Image to SD card
Download [Etcher](https://etcher.io/) and install onto your computer
Insert your SD Card into your computer, select the image file that you downloaded, and press _Flash_
[[images/etcher-write.png|Write image using Etcher]] 

WARNING! Make sure you are flashing the SD Card and not a hard drive on your computer
 
Your network settings will be automatically set to SSID: 'PINet' and password 'happybrackets'. See Option 2 of Connecting to the Network, below. You will not be able to edit these settings until you connect to the raspberry pi over ethernet or plug in a keyboard and monitor. 

## Connecting to your device
You can connect to your Raspberry PI using either WiFi or Ethernet.

### Connecting to the device via Ethernet
This assumes you have a standard home WiFi router, or similar, with two or more Ethernet sockets on it. Plug your device into your router using an Ethernet. Make sure your computer is connected to this router over WiFi or Ethernet. 

Start IntelliJ and open the HappyBrackets Project. The device should appear on the bottom in the plugin tool window.
[[images/setup/ethernet/connect-1.png|Connect PI 1]]


### Changing the WiFi configuration
You will first need to connect to your device using Ethernet.

If you are using Windows, we recommend that you install Git For Windows (https://gitforwindows.org/) as this will give you all the SSH functionality required to communicate with the PI.  

You can change the wireless setting manually or with a script. The advantage of using the script is that you can quickly and easily change the configuration of multiple devices without having to edit each file on each device manually.

Start IntelliJ and open the HappyBrackets Project. The device should appear on the bottom in the plugin tool window.
[[images/setup/ethernet/connect-1.png|Connect PI 1]]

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

When prompted to enter the Device Name, right click on the _B_ button for the device, which will display a context menu. Click the _Copy XXX.XXX.XXX.XXX to clipboard_ menu item (note that the value XXX.XXX.XXX.XXX will be the address detected).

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

Your device will not automatically try to connect to the network without you even requiring to reboot the device.  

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

# Security Notes

1) The disk image we share comes with the default RaspberryPi login details (user=pi, password=raspberry) and with ssh login enabled. This means that someone could log into your device and control it. You are strongly encouraged to change the Raspberry Pi user password from its default. To do this, when logged into your Pi type `sudo raspi-config` and select the option to change your password. 

2) Once set up on a Raspberry Pi, HappyBrackets runs a program that listens for incoming code commands. This exposes your Raspberry Pi to being hacked from anyone on the same local network, if they wished to do so, using the HappyBrackets library (you are sending code to the device, so they can too). As a simple measure, you should ensure that you operate on a closed network for which only you have access. However, as a security measure, the code being sent can also be encrypted, and you have the option to set your own matching passwords on the device and in the IntelliJ Plugin so that only your code can be sent (see [Configuring HappyBrackets](Configuring-HappyBrackets)). There is also an option in the HappyBrackets run.sh script that allows you to set the device *not* to listen for commands (useful if you have set a HappyBrackets action to autorun and don't need to live code the device), or to listen only to commands coming from localhost (useful when you are running the HappyBrackets client on your host computer). 

***

[<< Previous](Install-HappyBrackets-Plugin)

See also
[Setting up your computer](Setting-Up-Your-Computer-for-HappyBrackets)