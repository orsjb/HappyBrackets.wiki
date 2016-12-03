# Key elements to setting up HappyBrackets on Pi

From a clean disk image, you will want to get the following stuff set up on your device:
* correct audio configuration, overclocking, other key settings
* zeroconf
* wifi setup
* I2C setup
* auto login, auto run and hostname auto-configuration scripts
* HappyBrackets folder, located at /home/pi/HappyBrackets, containing
  * config directory and required config files
  * lib/HB.jar
  * run.sh script
  * data directory, containing audio directory

# Proposed process for managing / maintaining the Pi

To be completed.

For updating new versions of HB onto the Pi, a simple shell script that pushes a new HB.jar to the Pi. Other shell scripts can be used to push other key files to the Pi. Main key files include revised run.sh script, change this if you want to change the run parameters or have a composition load automatically, and audio files (place in data/audio).
We will aim to allow the IntelliJ plugin to have the functionality for users to:
* set their device’s wifi set up
* set their device’s login details
* send updates of HB.jar
* send files, including audio and data files, as well as possibly additional jar libraries if needed to the device.
Where this hasn't been implemented in IntelliJ plugin, we will simply use shell scripts.

# Preliminary notes on setting up a HappyBrackets Raspberry PI 2 on Raspbain-jessie-lite-2016-05-10 via Windows 7

you can try using this [guide] (https://www.raspberrypi.org/documentation/installation/installing-images/windows.md) or as an alternative (which will allow you to edit the file system) you can use the follwing Ubuntu VM setup instructions:
1. Set up an Ubuntu VM

  1. download [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads)
  2. download [Ubuntu Desktop Image](http://www.ubuntu.com/desktop)
  3. Install VirtualBox
  4. Launch VirtualBox

    1. New (Start the New VM wizard)
    2. Name your VM, Type: Linux, Version: (Ubuntu 64-bit)
    3. Recommend 4GB of ram (4096MB)
    4. Create a new Virtual Hard Drive
    5. use VDI format
    6. Use Dynamic allocation
    7. Allocate 40GB

  5. Start VM

    1. Select Ubuntu Image as install source
    2. Once booted select install Ubuntu
    3. Select download updates while installing and you may select install third party libraries (although they are not necessary for this task)
    4. Select erase disk and install, accept warning prompt
    5. Set your timezone
    6. Set Keyboard layout
    7. Pick a user name and set your machine name

  6. Restart VM once installation is finished

2. In Ubuntu VM

  1. *Optional:* from the Virtualbox menu select Devices -> Insert Guest additions CD, allow to run and install. Then you will be able to change your screen resolution. Restart the VM.
  2. Log in and open a web browser
  3. Download your raspbian image from [rapsberrypi.org](https://www.raspberrypi.org/downloads/raspbian/) *I recommend the Jessie lite image*
  4. Unpack zip file
  6. Insert your SD Card
  7. In the Virtualbox Vm menu go to Devices -> USB (or equivalent) -> <Your SD Card> (this will attatch your SD card to the VM
  8. refer to this guide for (writing a Raspbian image in linux)[https://www.raspberrypi.org/documentation/installation/installing-images/linux.md]
  11. once completed eject the device

3. Insert the SD card into your PI and you're ready to power on! (Make sure you have enough power, some USB ports may not supply enough. Use a GPO charger for best results.)

    

