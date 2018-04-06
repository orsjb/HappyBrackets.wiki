You may choose to install HappyBrackets from a new version of Raspbian.

Install software by running a script

From an existing fresh Linux installation (eg. Raspbian and [NOOBS](https://www.raspberrypi.org/documentation/installation/noobs.md), which is a bit easier to flash to a disk), ensure you have an internet connection, then run the following two commands at the commandline:

    wget --no-check-certificate -N https://raw.githubusercontent.com/orsjb/HappyBrackets/master/DeviceSetup/setup-image.sh
    
    bash setup-image.sh

NOTE: Do not use your only Raspberry Pi SD card as the changes made by the script may interact poorly with whatever custom setup you have for your system. We recommend a separate card to focus only on Happybrackets. The script is designed to interact with a fresh NOOBS system seamlessly. The script will eventually RENAME your Pi's hostname on its first restart. And it may also affect your network settings.  

To setup a pi to automatically connect to a network 'PINet' with password 'happybrackets' get the 'pinet.conf' file and append it to /etc/wpa_supplicant/wpa_supplicant.conf` using the following commands:

    wget --no-check-certificate -N https://raw.githubusercontent.com/orsjb/HappyBrackets/master/DeviceSetup/pinet.conf
    
    sudo bash -c "cat pinet.conf >> /etc/wpa_supplicant/wpa_supplicant.conf"
    
    rm pinet.conf

Alternatively, you can add additional networks to your Pi by typing the following from ssh terminal. Change network name and password to your system

    sudo su
    wpa_passphrase "network name" "network password" >> /etc/wpa_supplicant/wpa_supplicant.conf