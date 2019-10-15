
### Changing the WiFi configuration
You can change the WiFi configuration by copying a file directly to your SD card or by first connecting via SSH.

### Default Configuration
The HappyBrackets prebuilt images are configured to connect to a router with an SSID of _PINet_ and a password of  _happybrackets_. This is shown as follows:

    country=GB
    ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
    update_config=1
    network={
      ssid="PINet"
      scan_ssid=1
      key_mgmt=WPA-PSK
      psk="happybrackets"
    }


### Changing WiFi by writing to the SD Card
The easiest way to set WiFi on your Pi when first flashing is to firs create a file called wpa_supplicant.conf on your computer that contains the following (replace the network settings with the network that you want to use - for example, your home router)

    country=GB
    ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
    update_config=1
    network={
      ssid="network name"
      scan_ssid=1
      key_mgmt=WPA-PSK
      psk="network password"
    }

This file is also in the setup folder in HappyBrackets developer kit in the `DeviceSetup` folder.

Place the SD Card from your Pi into your computer and copy the wpa_supplicant.conf file you just created to it. Eject the disk and put back into your Pi.  When your Pi reboots, the new network settings will be copied to /etc/wpa_supplicant/wpa_supplicant.conf and the file will be removed from the boot directory


### Changing WiFi via SSH
You will first need to connect to your device using ssh. Follow the instructions in [[Logging-into-the-device-via-SSH]]  

You can change the WiFi network settings by manually editing the file /etc/wpa_supplicant/wpa_supplicant.conf

Alternatively, you can add additional networks to your Pi by typing the following from ssh terminal. Change the Network ID and password to your system

    sudo su
    wpa_passphrase "network name" "network password" >> /etc/wpa_supplicant/wpa_supplicant.conf


This will add the following to  /etc/wpa_supplicant/wpa_supplicant.conf

    network={
        ssid="network name"
        #psk="network password"
        psk=131e1e221f6e06e3911a2d11ff2fac9182665c004de85300f9cac208a6a80531
    }

You can now remove the plain text version of your password by removing the line `#psk="testingPassword"` from /etc/wpa_supplicant/wpa_supplicant.conf.    

`sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`

