# BLITZWOLF BW-SHP6

![BLITZWOLF BW-SHP6](images/devices/blitzwolf-bw-shp6.jpeg)

|Property|Value|
|---|---|
|Manufacturer|BlitzWolf|
|Product page|[BlitzWolf Link](https://www.blitzwolf.com/2300W-EU-WIFI-Smart-Socket-p-300.html)<br>[Aliexpress Link](https://www.aliexpress.com/item/BlitzWolf-BW-SHP6-EU-Plug-Metering-Version-WIFI-Smart-Socket-220V-240V-10A-Work-with-Amazon/32933098972.html)<br>[Banggood Link](https://www.banggood.com/BlitzWolf-BW-SHP6-EU-Plug-Metering-Version-WIFI-Smart-Socket-220V-240V-10A-Work-with-Amazon-Alexa-p-1356981.html)|
|Wiki page||
|Build flag|`BLITZWOLF_BWSHP2`|

## Introduction

* Rated voltage: AC 220-240V 
* Rated current: 10A (2300W)
* Product size: L7 x W4.4

It is the brother of BW SHP2 model, the hardware is a little bit different, but fully compatible with it. The hardware itself is a variant of Gosund SP-111, the images are used from one of that german language tutorial [tutorial](https://www.bastelbunker.de/gosund-sp111-mit-tasmota).

## Flashing

Open the device using philips screwdriver.

![BlitzWolf BW-SHP6 open](images/flashing/blitzwolf-bw-shp6-open.jpg)

Short GPIO0 and GND during boot to enter flash mode before connecting to the serial programmer. The power indicator LED will be strong red to confirm the device has entered this mode. As soon as the short is removed, the red color will be dimmed. The device will then be ready for flashing.

![BlitzWolf BW-SHP2 flashing circuit](images/flashing/blitzwolf-bw-shp6-board.jpg)

![BlitzWolf BW-SHP6 flashing circuit](images/flashing/blitzwolf-bw-shp6-pins.jpg)

Using windows flashing the compiled images offered here worked well doing:
* (reboot, short (7) with black, red light dims as you release the pin)
* esptool.py --port COM8 erase_flash
* (reboot, short (7) with black, red light dims as you release the pin)
* esptool.py --port COM8 write_flash --flash_mode dout 0x00000 espurna-1.13.1-blitzwolf-bwshp2.bin
* (reboot)
* connect wifi to test 'espurna_xxxxx' pw fibonacci 
* browse to http://192.168.4.1 (admin/fibonacci)
* logged in

For assembly I recommend some (hot) glue between screw and screwdriver, because when screw is not precisely in the hole, it can stuck and have to reopen the whole stuff. 