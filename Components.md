# raspberry pi 4B

the raspberry pi is the heart of this project. raspbian OS is the operation system. all applications and scripts can run on it and the hardware is also connected to it.

## specifications

![](https://blog.seeedstudio.com/wp-content/uploads/2020/05/44671590483676_.pic_hd-1030x611.png)

- Broadcom BCM2711, Quad core Cortex-A72 (ARM v8) 64-bit SoC @ 1.5GHz
- 2GB, 4GB or 8GB LPDDR4-3200 SDRAM (depending on model)
- 2.4 GHz and 5.0 GHz IEEE 802.11ac wireless, Bluetooth 5.0, BLE
- Gigabit Ethernet
- 2-lane MIPI DSI display port
- 2-lane MIPI CSI camera port
- 2 USB 3.0 ports; 2 USB 2.0 ports.
- Raspberry Pi standard 40 pin GPIO header (fully backwards compatible with previous boards)
- 2 × micro-HDMI ports (up to 4kp60 supported)
- 4-pole stereo audio and composite video port
- 5V DC via USB-C connector
- 5V DC via GPIO header
- H.265 (4kp60 decode), H264 (1080p60 decode, 1080p30 encode)
- OpenGL ES 3.0 graphics
- Micro-SD card slot for loading operating system and data storage
- Power over Ethernet (PoE) enabled (requires separate PoE HAT)
- Operating temperature: 0 – 50 degrees C ambient

# pi NoIR camera

![](https://imgaz2.staticbg.com/thumb/large/oaupload/banggood/images/34/E7/9CF835C4EC563534622B4D96AE7C6022.png)

the raspberry pi NoIR camera has no infrared filter in the lens. this makes it perfect for making photos and videos in a low light situation. so this is very good for this project, because there is never much light in a birdhouse.

### features

- Fixed focus lens on-board
- 8 megapixel native resolution sensor-capable of 3280 x 2464 pixel static images
- Supports 1080p30, 720p60 and 640x480p90 video
- Size 25mm x 23mm x 9mm
- Weight just over 3g
- Connects to the Raspberry Pi board via a short ribbon cable (supplied)
- Camera v2 is supported in the latest version of Raspbian, Raspberry Pi's preferred operating system

# pir motion sensor

![](https://rassoft.net/rassoftshop/165-large_default/hc-sr501-pir-infared-sensor-pyroelectric-motion-sensor-detector-module-for-arduino.jpg)
![](https://components101.com/sites/default/files/component_pin/PIR-Sensor-Pinout.png)

the HC-SR501 has been used to detect if a bird is inside the birdhouse.

### Features

- Automatic infrared detection (LHI778 probe design)
- Output goes high when objects enter the sensing range, and automatically returns to low when object leaves
- Optional photosensitive control
- Optional temperature compensation
- Trigger mode jumper
- Infrared technology (LHI778 probe design)
- high sensitivity | high reliability
- widely used especially for battery-powered products.
- L: Non-repeatable / delay mode: sensor goes low after the delay, regardless of the presence of the object.
- H: Repeatable: sensor stays high as long as any object is detected during the delay time.
- Wide operating voltage range
- Micro-amp power
- Output high signal: easy to achieve docking with the various types of circuit.

# power system

![Schermafbeelding 2020-11-08 033842](https://user-images.githubusercontent.com/61277904/98455778-6daee200-2175-11eb-8002-c346d81c9791.png)

### calculating operation time 

the consumption of the Raspberry pi 4 = 3.4W.
It consumes 24 hours a day, 7 days a week.

### Calculations Battery: 

3.4w x 24 hours = 81.6 Wh 
Because power (watt) = voltage (V) times current (A), you need 81.6/12 = 6.8 Ah per day with a 12 volt battery. 

Suppose you want to bridge two days. Then you need a 12 volt battery of at least 2 times 6.8 = 13.6 Ah. Because a lead-acid battery should never be completely discharged, but up to 50% on average, you certainly need a battery of 30Ah.

### Calculations solar panels: 

If there is 4 hours (full light) of sunshine again after 2 days, the battery needs to be refilled completely during these 4 hours to be able to bridge the next two sunless days. Per two days we use 2 times 81.6 = 163.2 Wh, so the capacity of the solar panel should be 163.2 Wh / 4 hours = 40.8 Watt. Because the capacity of panels is always specified based on the theoretically achievable power, we choose solar panels with a little more power.



[return to homepage](https://github.com/quinten-creator/nestkast/wiki)