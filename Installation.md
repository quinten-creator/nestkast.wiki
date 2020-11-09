# program

The program is called birdhouse.py. You can find it in the folder birdhouse.

This program will make sure that the camera will record the video's when there is a bird in the bird house. There will be a video recording of 5 minutes, and then a new recording will start. When the bird leaves the bird house, the video will immediately stop recording. The previous video will then be saved to the USB stick.

# file sharing

### why owncloud

Owncloud is a file-sharing system. You can retrieve your files from here. I use Owncloud because it is a simple and fast system. It would not have been easy to get the USB stick out of the Raspberry Pi if it is in the bird box with maybe birds in it.

owncloud will be installed automatically when you run the script.

If you want to install owncloud yourself you can follow this link

[tutorial owncloud](https://www.avoiderrors.com/owncloud-10-raspberry-pi-3-raspbian-stretch/)

### Wifi network

The use of WiFi has a number of advantages. You can connect wirelessly to a network. Because we do not always want to remove the USB stick from the bird's nest and do not want to connect a network cable, WiFi is the best option, you can simply connect to the WiFi and then download or delete all files via owncloud.

you can change your wifi ssid and password in the file
/etc/hostapd/hostapd.conf

ssid = network
wpa_passphrase = password

If you want to create your own wireless access point, you can follow this tutorial.

[tutorial wireless access point](https://thepi.io/how-to-use-your-raspberry-pi-as-a-wireless-access-point/)

# Script

For the installation you can choose the easy version or the step by step version. The easy version uses a bash script that automatically installs the remaining software. For example, you only have to do a few small adjustments yourself on the command line. For the step by step version you have to do everything yourself on the command line.

# step 1: Install Raspberry pi OS on SD card

To flash the downloaded image onto your SD card we're going use Etcher, a simple, cross-platform SD card writer and validator. Once you have Etcher installed, start it up. To give Etcher access to your SD card, your system may prompt you to grant administrative privileges.

To create a bootable balenaOS SD card, follow these steps:

1.  Click Select image and find your Raspberry Pi OS image file.
2.  If you haven't already done so, insert your SD card into your computer. Etcher will automatically detect it. If you have more than one SD card inserted, you will need to select the appropriate one.
3.  Click the Flash! button.

