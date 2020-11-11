# program

The program is called Cameratest.py. You can find it in the folder birdhouseinstalling.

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

# now choose whether you want to do the easy installation or the step by step installation

!!link naar de verschillende versie's zetten

## easy way

### step 1

info legend $ means a line of code

clone the repo:
$ wget ... 

unzip:
$ unzip birdhouseinstalling.zip

### step 2

if you want to use the default hotspot SSID and password got to step 3 (default SSID:RPI-WIFI,password: 123456789)
to change the SSID and password follow the next step

go to pi-ap:
$ cd birdhouseinstalling/pi-ap

edit varriables.sh:
$sudo nano variables.sh

edit line 31 & 33

line 31:
change SSIDNAME='RPI-WIFI' to what you want example SSIDNAME='wildlifecamera'

line 33:
change APWPA2PASSWD='123456789' to what you want example APWPA2PASSWD='wildlifecamera'

go back to home
$ cd

### step 3
run the installer

chanche the working directory to birdhouseinstalling
$ cd birdhouseinstalling

set execute permission on your script
$ sudo chmod 755 install.sh

to run your script
$ sudo ./install.sh

the script will install all programs and librairies

when you see the blue screen
You need to select yes and press enter to make the hotspot.

When the script is done the Rpi will reboot

### step 4

Now search for available WiFi networks and connect to the Raspberry Pi (default SSID: Rpi-WiFi, password: 123456789)

### step 5

Go to http://192.168.0.1/html/owncloud, choose your username, password then press storage and database and select database = SQLite and press finish setup

### step 6

go back to the terminal

edit the config.php file
$ cd /var/www/html/owncloud/config
$ sudo nano config.php

add this line above 'installed => true:
$ 'files_external_allow_create_new_local' => 'true',
save and exit the file

![owncloudconfig](https://user-images.githubusercontent.com/61277904/98871069-99331480-2474-11eb-8d42-93a21e212f51.png)

go back to the owncloud website

go to settings and select storragelimit
then Turn on external storage
press add storage en select local
then typ by configuration /mnt/USBdrive

### step 8
you're done
