Welcome to the usb-c wiki!

This wiki is about USB-C adapters, and compatible devices. There is also Yang (YDKB) HHKB adapter in the [repository](https://github.com/joric/usb-c).

* Notable articles: [[YDKB]], [[MX Master]].

## Adapters

### MC00x

There are MC00x and FMC00x. Closed source, can be soldered in place of MicroUSB.

![](https://github.com/user-attachments/assets/4fdeaad0-04e0-4a88-b6b9-f005461e441a)

* https://aliexpress.com/item/1005010560300623.html (here you can buy just 2 pcs for a test)
* https://aliexpress.com/wholesale?SearchText=MicroUSB+TypeC+Adapter+Board (Search)
* https://ozon.ru/t/R9TuDAF

F means reversed (V at left) and they are very rarely used, but check your devices beforehand. 

* MC002/MC002 adapters have an issue with data, D+/D- only work in one position, see comments on Ozon. MC004 and MC007 do not have this issue.
* The latest MC007 adapter is universal, so it can replace both MC002 and FMC002, depending on the soldering side.
* Note that MC002, MC004 and MC007 short MicroUSB ID pin to GND so just unsolder the ID pad if something goes wrong.

MC002 | MC004 | MC007 | MicroUSB
---|---|---|---
![mc002](https://github.com/user-attachments/assets/d1fc3939-e4cc-4190-8bf7-166964fa342a)|![mc004](https://github.com/user-attachments/assets/012ed566-569b-467f-852b-8ab27e4c255c)|![mc007](https://github.com/user-attachments/assets/cb6d95be-fdb3-45a0-88e3-5b97213a98b6)|![micro](https://github.com/user-attachments/assets/b52c1bb2-acc1-4219-ba95-17eb2520e72b)

I'd recommend buying MC004 but MC002 (with the single working-position data issue) are much cheaper.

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
