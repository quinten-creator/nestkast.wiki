# welcome
This project is about a nest box with camera monitoring and motion sensor.
And where you can get the files from a cloud on the raspberry pi.

## parts
short list 
- raspberry pi 4b
- a microSD card of at least 16GB or larger
- a USB flash drive of at least 16GB, but preferably larger 
- USB Type-C to USB-A 2.0 Male Cable
- pi noir camera V2
- Pir motion sensor
- solar panel
- battery
- Solar Controller PWM charge regulator
- regulator module

[for more information about the components click here](https://github.com/quinten-creator/nestkast/wiki/Components)

## structure

the hardware structure consists of
- installing the camera
- Connecting the pir sensor
- inserting the USB flash drive

[for more information about the structure click here](https://github.com/quinten-creator/nestkast/wiki/structure)

# instalation

## program

the program starts the camera by the pir sensor. if it is triggered, the camera will record for 5 minutes. if the bird is still in the bird's nest, it will film again for 5 minutes. this continues until the bird leaves. then the recording stops immediately. the recordings are then stored on a flash drive. 

[for more information about the program click here](https://github.com/quinten-creator/nestkast/wiki/Installation#program)

## file sharing 

### why owncloud

Owncloud is a file-sharing system. You can retrieve your files from here. I use Owncloud because it is a simple and fast system. It would not have been easy to get the USB stick out of the Raspberry Pi if it is in the bird box with maybe birds in it.

### Wifi network

The use of WiFi has a number of advantages. You can connect wirelessly to a network. Because we do not always want to remove the USB stick from the bird's nest and do not want to connect a network cable, WiFi is the best option, you can simply connect to the WiFi and then delete all files via owncloud.

## Script

For the installation you can choose the easy version or the step by step version. The easy version uses a bash script that automatically installs the remaining software. For example, you only have to do a few small adjustments yourself on the command line. For the step by step version you have to do everything yourself on the command line.

[for more information about the script click here](https://github.com/quinten-creator/nestkast/wiki/Installation#script)