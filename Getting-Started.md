## Setting up your computer

1. Download and install [IntelliJ IDEA](https://www.jetbrains.com/idea/). This is the Java development environment that HappyBrackets integrates with via its plugin.
2. Download the [HappyBrackets Developer Kit](http://www.happybrackets.net/downloads/HappyBracketsDeveloperKit.zip), unzip it, and put it somewhere permanent (e.g., in your Home folder or Documents folder). This contains the HappyBrackets plugin, an IntelliJ project containing examples, and a mirror of the project folder stored on the client devices.
3. Install the plugin: From IntelliJ, go to Preferences, then Plugins, then choose "Install plugin from disk", select the file "HappyBrackets_IntelliJ_Plugin.zip" from within the HappyBrackets Developer Kit folder. Restart IntelliJ. 
4. Open the project folder: From IntelliJ, select Open, and open the "HappyBrackets Project" from within the "HappyBrackets Developer Kit folder".

## Setting up your device(s)

###Option 1

Download our readymade disk image [here](https://www.dropbox.com/s/xwnu7lg4y60ix8q/HappyBrackets.iso?dl=0) (16GB image). 

Flash this onto a blank SD card using the instructions provided by Raspberry Pi [here](https://www.raspberrypi.org/documentation/installation/installing-images/). 

###Option 2

From an existing Linux installation (Debian flavour, works on the Raspberry Pi with Raspbian), ensure you have an internet connection, then run the following two commands at the commandline:

`wget --no-check-certificate -N https://raw.githubusercontent.com/orsjb/HappyBrackets/master/DeviceSetup/setup-image.sh`

`bash setup-image.sh`
