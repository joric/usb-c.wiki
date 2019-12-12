Welcome to the usb-c wiki!

## Disclaimer

No boards are tested yet, so no warranty whatsoever.

## Gerbers

I've uploaded test gerbers to [PCBS.io](https://pcbs.io/share/zyplm) that doesn't support oval plated slots and edge cuts.

* disable "Edge.Cuts" layer, enable "Margin" layer (make sure it matches Edge.Cuts)
* enable "Exclude PCB Edge layer from other layers", "Use Protel filename extensions"
* (drill file) enable "PTH and NPTH in a single file"

You can find already exported gerbers in the project repository.

## YDKB-C 1.0

The footprint used for Micro-USB is USB_Mini_B_Female_548190519.kicad_mod from digikey.

* [ydkb-c-1.0-gerbers.zip](https://github.com/joric/usb-c/raw/master/ydkb/gerbers/ydkb-c-1.0-gerbers.zip)