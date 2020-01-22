These boards are obsolete, hard to solder and not recommended for ordering.

No boards are tested yet, so no warranty whatsoever.

I use multiple drills to make oblong holes because PCBS.io doesn't support plated slots.

## YDKB-C

Target board: [YDKB Controller (HHKB BLE MOD upgrade module)](https://kbdfans.com/products/hhkb-ble-mod-upgrade-module) by [yangdigi](https://github.com/yangdigi). Current version: 1.0.

### Front
![](https://github.com/joric/usb-c/raw/master/ydkb/front.png)

### Back
![](https://github.com/joric/usb-c/raw/master/ydkb/back.png)

### Bill of materials

USB-C riser board uses the same components as in [nRFMicro](https://github.com/joric/nrfmicro):

* USB-C connector is MC-372 16-pin ([$0.19 for 1 pcs](https://www.aliexpress.com/item//32840308311.html))
* MicroUSB connector (optional) is 5P 4Legs ([$0.46 for 10 pcs](https://www.aliexpress.com/item//32868434389.html))
* Resistors are 5.1K in 0603 packages, need 2 pcs ([$0.61 for 100 pcs](https://www.aliexpress.com/item//32847135098.html))

MiniUSB footprint is a modified `USB_Mini_B_Female_548190519.kicad_mod` from digikey.

### PCB manufacturers

#### OSHPark

OSHPark charges just $0.85 for 3 boards with a purple mask, including international shipping (untrackable, takes about a month).

* https://oshpark.com/shared_projects/iPC3addC
* [ydkb-c-1.0-gerbers.zip](https://github.com/joric/usb-c/raw/master/ydkb/gerbers/ydkb-c-1.0-gerbers.zip)

#### PCBS.io

PCBS.io charges $0.70 for 4 boards (actually 6 boards) with black mask, including international shipping (9-20 days fabrication, 12-60 days shipping).

* https://pcbs.io/share/zyplm
* [ydkb-c-1.0-pcbs-io-gerbers.zip](https://github.com/joric/usb-c/raw/master/ydkb/gerbers/ydkb-c-1.0-pcbs-io-gerbers.zip)

#### Shipping log

Manufacturer | Total | Paid | Panelized | Shipped | Received | Days
---|--:|:-:|:-:|:-:|:-:|:-:
OSHPark|$0.85|2019-12-12|2019-12-13|2019-12-17| - | -
PCBS.io|$0.70|2019-12-12|2019-12-22|2019-12-30|2020-01-13|32

![](https://i.imgur.com/9vV1NeZ.png)

## Modification

Mind that PCBS.io doesn't support oval plated slots and edge cuts. To export for PCBS.io:

* disable "Edge.Cuts" layer, enable "Margin" layer (make sure it matches Edge.Cuts)
* enable "Exclude PCB Edge layer from other layers", "Use Protel filename extensions"
* (drill file) enable "PTH and NPTH in a single file"

## Pictures

### 6-pin USB-C connector (power only) vs MicroUSB

See https://www.aliexpress.com/item/32885941456.html

![](https://i.imgur.com/chY8hEl.jpg)

### 16-pin USB-C vs Micro USB 

See https://www.aliexpress.com/item/32840308311.html

![](https://i.imgur.com/o8kOyEo.jpg)

### 16-pin USB-C vs Micro USB (macro)

![](https://i.imgur.com/Ix8WZAA.jpg)
