Welcome to the usb-c wiki!

This wiki is about USB-C adapters, and compatible devices. There are some adapters collected in the [repository](https://github.com/joric/usb-c).

* Notable articles: [[YDKB]], [[MX Master]].

## Adapters

### MC00X

![](https://github.com/user-attachments/assets/14b3ac7b-fd20-46a7-a48a-9d437c945ca9)

Closed source, can be soldered in place of MicroUSB. You can buy just 2 pcs for a test.

There are MC002 and FMC002. The latter are reversed (V at left) and very rarely used, but check your devices beforehand.

* https://aliexpress.com/item/1005010560300623.html (2 pcs)
* https://aliexpress.com/wholesale?SearchText=MicroUSB+TypeC+Adapter+Board (Search)
* https://ozon.ru/t/R9TuDAF

Looks like FMC002/MC002 adapters have an issue with D+/D-, it only works in one position, see comments on Ozon. MC004 and MC007 do not have this issue.
Note that MC002, MC004 and MC007 all have ID pin connected to GND so try disconnecting ID if something goes wrong. I'd recommend buying MC004 but MC002 are much cheaper.

MC002 | MC004 | MC007 | MicroUSB
---|---|---|---
![mc002](https://github.com/user-attachments/assets/d1fc3939-e4cc-4190-8bf7-166964fa342a)|![mc004](https://github.com/user-attachments/assets/012ed566-569b-467f-852b-8ab27e4c255c)|![mc007](https://github.com/user-attachments/assets/cb6d95be-fdb3-45a0-88e3-5b97213a98b6)|![micro](https://github.com/user-attachments/assets/b52c1bb2-acc1-4219-ba95-17eb2520e72b)

## Pinout

### 16-pin USB-C vs Micro USB 

See https://www.aliexpress.com/item/32840308311.html

![](https://i.imgur.com/o8kOyEo.jpg)

### 16-pin USB-C vs Micro USB (macro)

![](https://i.imgur.com/Ix8WZAA.jpg)

### 6-pin USB-C connector

There were speculations about 6-pin USB-C connector. This connector is POWER ONLY, NO DATA!!! I am not using it.

![](https://i.imgur.com/CdgiX4f.jpg)

6-pin connector on Aliexpress: https://www.aliexpress.com/item/32885941456.html POWER AND CC ONLY, NO DATA PINS!

![](https://i.imgur.com/chY8hEl.jpg)

## References

* https://www.eevblog.com/forum/projects/type-c-in-micro-usb-footprint-(female-connectors)/
