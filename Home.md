Welcome to the usb-c wiki!

## Disclaimer

No boards are tested yet, so no warranty whatsoever.

I use multiple drills to make oblong holes because PCBS.io doesn't support plated slots.

## Hasu

Hasu makes his own USB-C riser boards now. Mind that battery life on Hasu controllers was pretty abysmal last time I checked (Hasu worked for about 2 days with a 2500 mAh battery, YDKB works for 10 days with the same battery and the same use case). There's also a 3-rd party USB-C riser board for the Hasu controller by [manistein](https://github.com/manisteinn). Also if you like MicroUSB more than USB-C (I do) you can just replace MiniUSB with MicroUSB (Hasu controller has compatible SMD footprint, YDKB uses TH).

* [[TMK] HHKB Alt Controller with USB Type-C connector](https://geekhack.org/index.php?topic=103495.0) (GeekHack)
* [USB type C connector board for TMK Alt HHKB board](https://github.com/manisteinn/usb-type-c-hhkb) (GitHub)
* [Hasu controller with MicroUSB in place of MiniUSB](https://imgur.com/a/aZIS1) (Imgur)

## YDKB

Current version: 1.0. Target board: [YDKB Controller (HHKB BLE MOD upgrade module)](https://kbdfans.com/products/hhkb-ble-mod-upgrade-module) by [yangdigi](https://github.com/yangdigi).

### Bill of materials
USB-C riser board uses basically the same components as in [nRFMicro](https://github.com/joric/nrfmicro):

* USB-C connector is MC-372 16-pin ([$0.19 for 1 pcs](https://www.aliexpress.com/item//32840308311.html))
* MicroUSB connector (optional) is 5P 4Legs ([$0.46 for 10 pcs](https://www.aliexpress.com/item//32868434389.html))
* Resistors are 5.1K in 0603 packages ([$0.61 for 100 pcs](https://www.aliexpress.com/item//32847135098.html))

MiniUSB footprint is a modified `USB_Mini_B_Female_548190519.kicad_mod` from digikey.

### PCB manufacturers

#### OSHPark

You could try using [OSHPark](https://oshpark.com/), it could be faster. Use gerbers from the project repository. OSHPark charges just $0.85 for 3 boards, including international shipping (takes about a month).

* https://oshpark.com/shared_projects/iPC3addC
* [ydkb-c-1.0-gerbers.zip](https://github.com/joric/usb-c/raw/master/ydkb/gerbers/ydkb-c-1.0-gerbers.zip)

#### PCBS.io

Boards published on [PCBS.io](https://pcbs.io) so you don't need to download anything. $0.70 for 4 boards with international shipping. It might take a while though (9-20 days fabrication, 12-60 days shipping).

* https://pcbs.io/share/zyplm
* [ydkb-c-1.0-pcbs-io-gerbers.zip](https://github.com/joric/usb-c/raw/master/ydkb/gerbers/ydkb-c-1.0-pcbs-io-gerbers.zip)

#### Shipping log

Manufacturer | Cost | Paid | Panelized | Shipped | Received
---|--:|:-:|:-:|:-:|:-:
OSHPark|$3.85|2019-12-12|2019-12-13|2019-12-17| -
PCBS.io|$3.70|2019-12-12| - | - | -

## Modification

Mind that PCBS.io doesn't support oval plated slots and edge cuts. To export for PCBS.io:

* disable "Edge.Cuts" layer, enable "Margin" layer (make sure it matches Edge.Cuts)
* enable "Exclude PCB Edge layer from other layers", "Use Protel filename extensions"
* (drill file) enable "PTH and NPTH in a single file"

## References

* https://kbdfans.com/products/hhkb-ble-mod-upgrade-module
* https://imgur.com/a/fY6lVmt (album on Imgur, lots of pictures)
* [Alternative Controller for HHKB](https://geekhack.org/index.php?topic=12047.msg2842820#msg2842820) (GeekHack)
* [HHKB BLE/USB Mod. No big ass. Nice look as original.](https://redd.it/be71vx) (Reddit)
* [HHKB BLE MOD (Bluetooth 4.0 - YANG Module from KBDFAN)](https://redd.it/ct7h0w) (Reddit)
* [USB type C connector board for TMK Alt HHKB board](https://github.com/manisteinn/usb-type-c-hhkb) (USB-C adapter for Hasu controller)

