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

Download the [HappyBrackets Developer Kit](http://www.happybrackets.net/downloads/HappyBracketsDeveloperKit.zip), unzip it, and put it somewhere permanent (e.g., in your Home folder or Documents folder). This contains the HappyBrackets plugin, an IntelliJ project containing examples, and a mirror of the project folder stored on the client devices.

## Configure IntelliJ IDEA
The IntelliJ package needs to be configured before you can develop on it. This involves two steps. First, you need to configure IntelliJ to work with the Java Development Kit. Second, you need to install the HappyBrackets Plugin.

### Configure JDK 8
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

4. Open the project folder: From IntelliJ, select Open, and select the folder "HappyBrackets Project" which lives within the "HappyBrackets Developer Kit" folder. 

If you find that you have any red text indicating errors in your project, or if you are unable to run the programs, then the most likely reason for this is that IntelliJ is not configured with the correct Java Development Kit (even though you have installed it). This is a common problem on Windows. If this happens then go to the "File" menu and choose "Project Structure...". Under the "Project" tab there is a chooser to choose the Project SDK. You may need to select "New" and then "JDK". This will allow you to choose a folder where your Java 8 JDK lives.

# Setting up your Raspberry Pi(s)

There are two parts to setting up your Raspberry Pi: 
1. install the software on the SD card, then
2. make sure that your Raspberry Pi can connect to the network.

## Option 1 - Install software by flashing entire SD Card image

Download our readymade disk image from http://www.happybrackets.net/downloads/. 

Flash this image onto a blank SD card using the instructions provided by Raspberry Pi [here] (https://www.raspberrypi.org/documentation/installation/installing-images/). Make sure you replace the name of the image they suggest (eg 'path_of_your_image.img') to flash with the image you've downloaded from us after it has been unzipped. 

WARNING! Follow the instructions very carefully as you can cause damage to your computer as listed in the instructions. 
 
Your network settings will be automatically set to SSID: 'PINet' and password 'happybrackets'. See Option 2 of Connecting to the Network, below. You will not be able to edit these settings until you connect to the raspberry pi over ethernet or plug in a keyboard and monitor. 


## Option 2 - Install software by running a script

From an existing fresh Linux installation (eg. Raspbian and [NOOBS](https://www.raspberrypi.org/documentation/installation/noobs.md), which is a bit easier to flash to a disk), ensure you have an internet connection, then run the following two commands at the commandline:

`wget --no-check-certificate -N https://raw.githubusercontent.com/orsjb/HappyBrackets/master/DeviceSetup/setup-image.sh`

`bash setup-image.sh`

NOTE: Do not use your only Raspberry Pi SD card as the changes made by the script may interact poorly with whatever custom setup you have for your system. We recommend a separate card to focus only on Happybrackets. The script is designed to interact with a fresh NOOBS system seamlessly. The script will eventually RENAME your Pi's hostname on its first restart. And it may also affect your network settings.  

To setup a pi to automatically connect to a network 'PINet' with password 'happybrackets' get the 'interfaces' file and copy it to /etc/network` using the following commands:

`wget --no-check-certificate -N https://raw.githubusercontent.com/orsjb/HappyBrackets/master/DeviceSetup/interfaces`

`sudo mv interfaces /etc/network/interfaces`

# Getting your device(s) on the network

## Option 1 - Connect to your device and edit settings 

So you want to tell the device which network you want it to connect to. To connect to the device you will either have to connect it to a screen and keyboard, or connect the device to your network using an ethernet cable and then use the commandline to log into the device. 

### Connecting to the device via ethernet

NOTE: even if you are connecting via Ethernet you will need to have your WiFi dongle plugged in (included on Raspberry Pi 3). This is because the device uses the WiFi MAC address to generate the unique hostname it will use to identify itself.

This assumes you have a standard home WiFi router, or similar, with two or more ethernet sockets on it. Plug your device into your router via ethernet. Make sure your computer is connected to the router over WiFi or ethernet. If you are on a Mac or Windows/Linux machine that has zeroconf (bonjour) set up then your device should appear under Network. The device name will be something like "hb-0ab69495fe15". To remotely log into the device, open a terminal window (Mac/Linux) and type `ssh pi@hb-0ab69495fe15.local`. When prompted for a password, enter raspberry. You should then be logged into the device.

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


You can then edit the entries for wpa-ssid and wpa-psk accordingly. To save your changes, enter `control-x`, then press 'y' to confirm, and hit return. Restart the device without any wired network connection.

## Option 2 - Connect to your device by changing wifi router settings

The device disk-image that is distributed is set up to default to the WiFi network "PINet" with password "happybrackets". To change this configuration might require you to use the device with a screen and keyboard OR connect using ethernet. 

Alternatively, you could just create this network configuration on your phone (personal hotspot) or on a regular WiFi router by changing the WiFi network settings. The devices will then all connect to this network automatically if the SSID is "PINet" with password "happybrackets". 

NOTE ABOUT PHONES: If you are using an Android phone to connect to your Pi using a personal hotspot most of them will allow you to set both the SSID and password (some will give more options than others). If you are using an **iOS phone** with a personal hotspot, howeevr, you can change the password, but will **not** be allowed to edit the SSID on the phone itself. You will need to change the whole name of the phone using iTunes. Once you do this, however, you should be able to use your iOS phone to act as a WiFi router to connect to your Pi. 

# Security Notes

1) The disk image we share comes with the default RaspberryPi login details (user=pi, password=raspberry) and with ssh login enabled. This means that someone could log into your device and control it. You are strongly encouraged to change the Raspberry Pi user password from its default. To do this, when logged into your Pi type `sudo raspi-config` and select the option to change your password. 

2) Once set up on a Raspberry Pi, HappyBrackets runs a program that listens for incoming code commands. This exposes your Raspberry Pi to being hacked from anyone on the same local network, if they wished to do so, using the HappyBrackets library (you are sending code to the device, so they can too). As a simple measure, you should ensure that you operate on a closed network for which only you have access. However, as a security measure, the code being sent can also be encrypted, and you have the option to set your own matching passwords on the device and in the IntelliJ Plugin so that only your code can be sent (see [Configuring HappyBrackets](Configuring-HappyBrackets)). There is also an option in the HappyBrackets run.sh script that allows you to set the device *not* to listen for commands (useful if you have set a HappyBrackets action to autorun and don't need to live code the device), or to listen only to commands coming from localhost (useful when you are running the HappyBrackets client on your host computer). 
