Welcome to the usb-c wiki!

## Disclaimer

No boards are tested yet, so no warranty whatsoever.

## PCBS.io

[PCBS.io](https://pcbs.io/share/zyplm) is the cheapest manufacturer but it doesn't support oval plated slots and edge cuts.

* disable "Edge.Cuts" layer, enable "Margin" layer (make sure it matches Edge.Cuts)
* enable "Exclude PCB Edge layer from other layers", "Use Protel filename extensions"
* (drill file) enable "PTH and NPTH in a single file"

You can find already exported gerbers in the project repository.

## YDKB-C 1.0

USB-C converter board for the YDKB HHKB BLE controller by Yangdigi: https://kbdfans.com/products/hhkb-ble-mod-upgrade-module

* USB-C connector is MC-372 16-pin ([$0.19 for 1 pcs](https://www.aliexpress.com/item//32840308311.html))
* MicroUSB connector (optional) is 5P 4Legs ([$0.46 for 10 pcs](https://www.aliexpress.com/item//32868434389.html))
* Resistors are 5.1K in 0603 packages ([$0.61 for 100 pcs](https://www.aliexpress.com/item//32847135098.html))

Basically the same components that are used in [nRFMicro](https://github.com/joric/nrfmicro).

The footprint used for Mini-USB is `USB_Mini_B_Female_548190519.kicad_mod` from digikey.