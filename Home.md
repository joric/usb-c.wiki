Welcome to the usb-c wiki!

## Disclaimer

No boards are tested yet, so no warranty whatsoever.

## PCBS.io

[PCBS.io](https://pcbs.io/share/zyplm) is the cheapest manufacturer but it doesn't support oval plated slots and edge cuts layer.

* disable "Edge.Cuts" layer, enable "Margin" layer (make sure it matches Edge.Cuts)
* enable "Exclude PCB Edge layer from other layers", "Use Protel filename extensions"
* (drill file) enable "PTH and NPTH in a single file"

It's published on the site so you don't need to download anything. $0.70 for 4 boards with shipping. Delivery terms are shaky though. My first order (another board) took 19 days, the last one is still in transit after two months.

* https://pcbs.io/share/zyplm

## OSHPark

You could try using [OSHPark](https://oshpark.com/), it could be faster but more expensive. Use gerbers from the project repository. OSHPark charges just $0.85 for 3 boards, including shipping.

* [ydkb-c-1.0-gerbers.zip](https://github.com/joric/usb-c/raw/master/ydkb/gerbers/ydkb-c-1.0-gerbers.zip)

## YDKB-C 1.0

Target board: https://kbdfans.com/products/hhkb-ble-mod-upgrade-module

USB-C riser board uses basically the same components that are used in [nRFMicro](https://github.com/joric/nrfmicro):

* USB-C connector is MC-372 16-pin ([$0.19 for 1 pcs](https://www.aliexpress.com/item//32840308311.html))
* MicroUSB connector (optional) is 5P 4Legs ([$0.46 for 10 pcs](https://www.aliexpress.com/item//32868434389.html))
* Resistors are 5.1K in 0603 packages ([$0.61 for 100 pcs](https://www.aliexpress.com/item//32847135098.html))

The Mini-USB footprint is modified `USB_Mini_B_Female_548190519.kicad_mod` from digikey.