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

- [easy way](https://github.com/quinten-creator/nestkast/wiki/Installation#easy-way)
- [step by step](https://github.com/quinten-creator/nestkast/wiki/Installation#step-by-step)

# easy way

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

# step by step 

step by step instructions
Open the Raspberry Pi Terminal or use Putty. SSH using Windows

## Step 1: update & upgrade
sudo apt-get update
sudo apt-get upgrade -y

## Step 2: Install all necessary packages
install python 3

sudo apt install python3-pip
install apache2, sqlite and php

sudo apt-get install apache2 sqlite -y
sudo apt-get install php7.3 php7.3-gd php7.3-sqlite3 php7.3-curl libapache2-mod-php -y
sudo apt-get install php php-gd php-sqlite3 php-curl libapache2-mod-php -y
sudo apt-get install smbclient -y
sudo apt install -y apache2 mariadb-server libapache2-mod-php7.3 php7.3-gd php7.3-json php7.3-mysql php7.3-curl php7.3-intl php7.3-mcrypt php-imagick php7.3-zip php7.3-xml php7.3-mbstring
sudo apt-get install php-mysql php-mbstring php-gettext php-intl php-redis php-imagick php-igbinary php-gmp php-curl php-gd php-zip php-imap php-ldap php-bz2 php-phpseclib php-xml -y
sudo a2enmod rewrite

### Install mariadb server & client

sudo apt install mariadb-server mariadb-client -y

### install python camera & mp4BOX

sudo apt install python3-picamera -y
sudo apt install gpac -y

### Install for hotspot

sudo apt install hostapd -y
sudo apt install dnsmasq -y
sudo DEBIAN_FRONTEND=noninteractive apt install -y netfilter-persistent iptables-persistent

### Install gpiozero

sudo apt install python3-gpiozero
sudo apt install python-gpiozero
sudo pip3 install gpiozero
sudo pip install gpiozero

## Step 3: remove default html page

cd /var/www/html
sudo rm index.html
sudo chown -R www-data:www-data /var/www/

## Step 4: Write the python program

cd 
nano cameratest.py

### then copy/paste the program

from picamera import PiCamera
from gpiozero import MotionSensor
from time import sleep

import time
import os

camera = PiCamera()
pir = MotionSensor(4)
teller = 0
recording = 0

#usb mount
os.system("sudo mount /dev/sda1 /mnt/USBdrive/")
print("USB mounted")
sleep(3)
while True:
	if pir.motion_detected and recording == 0:
		recording = 1
		now = time.strftime("%d_%m_%y_%H_%M_%S")
		camera.start_recording('/mnt/USBdrive/movie' + now + '.h264')
		print('recording')
	if pir.motion_detected == False and recording == 1:
		camera.stop_recording()
		print("stop record")
		recording = 0
	sleep(1)
	teller = teller + 1
	if teller >= 300 and recording == 1 :
		camera.stop_recording()
		now = time.strftime("%d_%m_%y_%H_%M_%S")
		camera.start_recording('/mnt/USBdrive/movie' + now +'.h264')
		print('switch record')
		teller = 0
### save and exit the program

## step 5: autostart the python program

sudo nano /lib/systemd/system/startcamera.service

### add in the following text

[Unit]
 Description=My Sample Service
 After=multi-user.target

 [Service]
 Type=idle
 ExecStart=/usr/bin/python /home/pi/camera_PIR_mp4.py

 [Install]
 WantedBy=multi-user.target

### You should save and exit the nano editor. In order to store the script’s text output in a log file you can change the ExecStart line to:

ExecStart=/usr/bin/python /home/pi/camera_PIR_mp4.py > /home/pi/camera_PIR_mp4.log 2>&1

### The permission on the unit file needs to be set to 644 :

sudo chmod 644 /lib/systemd/system/startcamera.service

### Now the unit file has been defined we can tell systemd to start it during the boot sequence :

sudo systemctl daemon-reload
sudo systemctl enable startcamera.service

### Make the log file

cd
nano camera_PIR_mp4.log

### save the empty file and exit.

## Step 6: download & unzip owncloud

sudo wget https://download.owncloud.org/community/owncloud-complete-20200731.zip
sudo mv owncloud-complete-20200731.zip /var/www/html
cd /var/www/html
sudo unzip -q owncloud-complete-20200731.zip
cd owncloud
sudo mkdir data
sudo chown www-data:www-data /var/www/html/owncloud/data
sudo chmod 750 /var/www/html/owncloud/data
cd

## step 7: install the wifi hotspot

### To install the hotspot you need to copy this git repositry.

git clone https://github.com/f1linux/pi-ap

### Change working path to:

cd pi-ap

### because we need a hotspot without internet we need to edit the install.sh file a bit.

sudo nano install.sh

### edit eth0 to wlan0

### save and exit

sudo nano variables.sh

### Edit default values in "variables.sh" file. Although pi-ap will probably "just-work" without changing anything (assuming you're not using same subnet as the Pi's 192.168.0.0/28 used to assign AP clients IPs). I really suggest you change at least the SSID & APWPASSWD variables:

### save and exit
### now install the hotspot

cd /pi-ap
sudo chmod 755 install.sh

#### To run your script, enter:
sudo ./install.sh

### Press enter to make the hotspot.
### When the script is done the Rpi will reboot

## Step 8: setup of Owncloud

### Now search for available WiFi networks and connect to the Raspberry Pi.

### Go to http://192.168.0.1/html/owncloud, choose your username, passwordand and press then on storage & database, choose then the database = SQLite and press finish setup

### Go back to terminal:

### edit the config.php file
 cd /var/www/html/owncloud/config
 sudo nano config.php

### add this line above 'installed => true:
 'files_external_allow_create_new_local' => 'true',
### save and exit the file

### go back to the owncloud website

### go to settings and select storragelimit then Turn on external storage press add storage en select local then typ by configuration /mnt/USBdrive

## step 9

### you're done

### bron script: Lander-creator/raspberry-pi-bird-camera

[return to homepage](https://github.com/quinten-creator/nestkast/wiki)



