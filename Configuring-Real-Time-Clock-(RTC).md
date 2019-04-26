The Raspberry Pi does not come with a real-time clock installed so you will need to add one if you require your device to remember the time when it is powered. 

The following devices have been tested 

## Adafruit PiRTC - PCF8523 
The tutorial at [https://learn.adafruit.com/adding-a-real-time-clock-to-raspberry-pi/set-rtc-time](https://learn.adafruit.com/adding-a-real-time-clock-to-raspberry-pi/set-rtc-time) is quite helpful. 
Although the instructions are for Jessie, they work OK for Stretch also.

With Raspbian Stretch, add the following line to your `/boot/config.txt` file. Add the text according to your device
`dtoverlay=i2c-rtc,pcf8523`

