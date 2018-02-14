# Setting up your computer
## Java 8 development kit

Make sure the Oracle Java 8 development kit (JDK8) is installed. At a terminal you can type "java -version" to see if it is installed. 
[[images/setup/java/mac-java-env.png|Mac Terminal]]

If you see something like "java version "1.8.0_91"" returned then you're good (don't worry about the last two numbers, or if you have a later version). 

If not head to the [Oracle JDK8 download page](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and follow the installation instructions.

## Intellij IDEA
Download and install [IntelliJ IDEA](https://www.jetbrains.com/idea/). This is the Java development environment that HappyBrackets integrates with via its plugin. When you get to the download page, select the Free Community version

[[images/setup/intellij/download-intellij.png|Intellij IDEA Download Page]]

## Download HappyBrackets HappyBrackets Developer Kit

Download the [HappyBrackets Developer Kit](http://www.happybrackets.net/downloads/happy-brackets-sdk.php), unzip it, and put it somewhere permanent (e.g., in your Home folder or Documents folder). This contains the HappyBrackets plugin, an IntelliJ project containing examples, and a mirror of the project folder stored on the client devices.

## Configure IntelliJ IDEA
The IntelliJ package needs to be configured before you can develop on it. This involves two steps. First, you need to configure IntelliJ to work with the Java Development Kit. Second, you need to install the HappyBrackets Plugin.

### Configure JDK 8 on IntelliJ
We need to configure Intellij so it will know where to load the Java 8 SDK.

Start IntelliJ and close any projects if you had opened or created one.

From the _Configure_ dropdown, select _Project Defaults_ and then _Project Structure_.
[[images/setup/intellij/jdk-1.png|Intellij Configure JDK 1]]

See if the JDK has been automatically detected by Intellij. Click _SDK's_ under the _Platform Settings_ section and check that you have _1.8_ installed, as shown in the image below. If it is not, we will need to configure this.

[[images/setup/intellij/mac-java-SDK.png|Intellij Configure JDK 2]]

If _1.8_ was not displayed, click on the _+ (Add New SDK)_ button.

[[images/setup/intellij/jdk-3.png|Intellij Configure JDK 3]]

Select _JDK_ option

[[images/setup/intellij/jdk-4.png|Intellij Configure JDK 4]]

Navigate to the path where the SDK is installed.
[[images/setup/intellij/mac-java-SDK-2.png|Intellij Configure JDK 5]]

on a windows machine, it may look like this.
[[images/setup/intellij/jdk-5.png|Intellij Configure PC JDK 5]]

After selecting the folder, click the _Apply_ button, followed by _OK_.
[[images/setup/intellij/mac-java-SDK-3.png|Intellij Configure JDK 6]]

## Configure HappyBrackets IntelliJ Plugin
Select _PLugins_ from the _Configure_ dropdown
[[images/setup/intellij/plugin-1.png|Intellij Configure Plugin 1]]

Click _Install plugin from disk_
[[images/setup/intellij/plugin-2.png|Intellij Configure Plugin 2]]

Select the file "HappyBrackets_IntelliJ_Plugin.zip" from within the HappyBrackets Developer Kit folder, and then click _OK_. 
[[images/setup/intellij/plugin-3.png|Intellij Configure Plugin 3]]

Restart IntelliJ. More detailed installation and usage instructions are [here](Using-the-HappyBrackets-IntelliJ-Plugin).

[[images/setup/intellij/plugin-4.png|Intellij Configure Plugin 4]]

## Open HappyBbackets Project
From IntelliJ File menu, go to the folder called HappyBrackets Project and press Open. DO NOT select HappyBrackets Project.iml.

[[images/open-project.png|Open Project]]

After opening, you should see the Plugin Displayed on the right and a menu giving you access to the examples
[[images/project-opened.png|Open Project]]

# Setting up your Raspberry Pi(s)

There are two parts to setting up your Raspberry Pi: 
1. install the software on the SD card, then
2. make sure that your Raspberry Pi can connect to the network.

## Install software by flashing entire SD Card image
### Download Raspberry PI Image
Download our ready made [HappyBrackets PI Disk Image](http://www.happybrackets.net/downloads/happy-brackets-image.php)

Unzip the file so it will have a .img extension.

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

If you are using Windows, we recommend that you install Git For Windows (https://gitforwindows.org/) as this will give you all the SSH functionality required to communicate with the PI.

Start IntelliJ and open the HappyBrackets Project. The device should appear on the bottom in the plugin tool window.
[[images/setup/ethernet/connect-1.png|Connect PI 1]]

Right click on one of the grey buttons and a popup menu will appear. Select the _Copy SSH hb-xxxxx to clipboard_ menu item. Note that the name of the device may be different. The SSH command has just been pasted to the clipboard.
[[images/setup/ethernet/connect-2.png|Connect PI 2]]

If you are using a Mac, open a terminal window and paste the clipboard to the screen. If you are using Windows, run Git Bash and paste. The command will be pasted on your screen. Note that the numbers after _pi_ will be different.
[[images/setup/ethernet/connect-3.png|Connect PI 3]]

When prompted for a password, enter raspberry. You should then be logged into the device.
[[images/setup/ethernet/connect-4.png|Connect PI 4]]

### Changing the WiFi configuration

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

NOTE ABOUT PHONES: If you are using an Android phone to connect to your Pi using a personal hotspot most of them will allow you to set both the SSID and password (some will give more options than others). If you are using an **iOS phone** with a personal hotspot, howeevr, you can change the password, but will **not** be allowed to edit the SSID on the phone itself. You will need to change the whole name of the phone using iTunes. Once you do this, however, you should be able to use your iOS phone to act as a WiFi router to connect to your Pi. 

# Security Notes

1) The disk image we share comes with the default RaspberryPi login details (user=pi, password=raspberry) and with ssh login enabled. This means that someone could log into your device and control it. You are strongly encouraged to change the Raspberry Pi user password from its default. To do this, when logged into your Pi type `sudo raspi-config` and select the option to change your password. 

2) Once set up on a Raspberry Pi, HappyBrackets runs a program that listens for incoming code commands. This exposes your Raspberry Pi to being hacked from anyone on the same local network, if they wished to do so, using the HappyBrackets library (you are sending code to the device, so they can too). As a simple measure, you should ensure that you operate on a closed network for which only you have access. However, as a security measure, the code being sent can also be encrypted, and you have the option to set your own matching passwords on the device and in the IntelliJ Plugin so that only your code can be sent (see [Configuring HappyBrackets](Configuring-HappyBrackets)). There is also an option in the HappyBrackets run.sh script that allows you to set the device *not* to listen for commands (useful if you have set a HappyBrackets action to autorun and don't need to live code the device), or to listen only to commands coming from localhost (useful when you are running the HappyBrackets client on your host computer). 
