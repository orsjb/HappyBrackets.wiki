Once your device is set up to use HappyBrackets it should connect to the default WiFi network and using zeroconf (Bonjour) should be visible on the network. Your device's network hostname will be of the form hb-abcd12345678 where the latter part of the name is derived from your device's MAC address. This hostname should appear in your system's network browser and should also appear as the device's name in the IntelliJ HappyBrackets plugin. Note that the hostname is sometime appended with ".local". This is a feature of the network autodiscover process. 


Once you have found the device's name you can use the ssh command to connect to it:

`ssh pi@hb-abcd12345678.local`

Alternatively, right click on the device in the device window and select "Copy SSH command to clipboard" and paste that into terminal. If you are using Windows, Git Bash is the preferred ssh program.

You will be prompted to enter your password. The default password is "raspberry".

You should immediately change your password. Log into the device and call `sudo raspi-config` and select the option to change your password. 

You can also change the WiFi network settings by editing the file /etc/wpa_supplicant/wpa_supplicant.conf

Alternatively, you can add additional networks to your Pi by typing the following from ssh terminal. Change Network ID and password to your system

`sudo su`

`wpa_passphrase "testing" "testingPassword" >> /etc/wpa_supplicant/wpa_supplicant.conf`


This will add the following to  /etc/wpa_supplicant/wpa_supplicant.conf

`network={`

        `ssid="testing"`

        `#psk="testingPassword"`

        `psk=131e1e221f6e06e3911a2d11ff2fac9182665c004de85300f9cac208a6a80531`

`}`

You can now remove the plain text version of your password by removing the line `#psk="testingPassword"` from /etc/wpa_supplicant/wpa_supplicant.conf.    

`sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`

If you want to completely overwrite your network settings, create a file called wpa_supplicant.conf on your computer that contains the following (replace the network settings with the network that you want to use - for example, your home router)

    `country=GB`
    `ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev`
    `update_config=1`
    `network={`
      `ssid="network name"`
      `scan_ssid=1`
      `key_mgmt=WPA-PSK`
      `psk="network password"`
    `}`

Place the SD Card from your Pi into your computer and copy the wpa_supplicant.conf file you just created to it. Eject the disk and put back into your Pi.  When your Pi reboots, the new network settings will be copied to /etc/wpa_supplicant/wpa_supplicant.conf and the file will be removed from the boot directory