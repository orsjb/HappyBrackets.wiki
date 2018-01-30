## Copying Raspberry Pi image to a Disk image
Copying the Disk image from the PI SD card can be done on windows using
[Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/files/latest/download)
After downloading and installing, insert your working Raspberry Pi image into an SD Card reader and plug it in to your computer.

First, you need to find out the disk ID using _Windows Disk Management_

[[images/windows-diskmanagement.png|Windows Disk Management]]
We can see that on my machine it shows up as disk F:

Next start up _Win32 Disk Imager_ and select the drive in the Device dropdown. Select the save location and give it an _.img_ extension. Also, check the _Read Only Allocated Partitions_ checkbox and click the _Read_ button
[[images/win32-disk-imager.png|Read image using Win32 Disk Imager]]

The image should be saved to the location specified

## Writing Disk Image to PI using Windows
Insert your SD Card into the SD Card reader and plug into the computer. Identify which drive is the SD Card as per per instruction for Copying Raspberry Pi image to a Disk image 

Select the _file_, _device_, and click the _Write _button

[[images/win32-disk-imager-write.png|Write image using Win32 Disk Imager]]

## Writing Image to Rapsberry Pi using macOs
Download [Etcher](https://etcher.io/) and install onto your computer
Insert your SD Card into your computer, select the image file, and press _Flash_
[[images/etcher-write.png|Write image using Etcher]]


