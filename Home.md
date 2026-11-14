Welcome to the usb-c wiki!

This wiki is about USB-C adapters, and compatible devices. There is also Yang (YDKB) HHKB adapter in the [repository](https://github.com/joric/usb-c).

* Notable articles: [[YDKB]], [[MX Master]].

## Adapters

### MC00x

Closed source, soldered in place of MicroUSB. There are MC00x and FMC00, F means reversed (V at left), it's rare but happens.

![](https://github.com/user-attachments/assets/4fdeaad0-04e0-4a88-b6b9-f005461e441a)

**Shops**

* https://aliexpress.com/item/1005010560300623.html (here you can buy just 2 pcs for a test)
* https://aliexpress.com/wholesale?SearchText=MicroUSB+TypeC+Adapter+Board (Search)
* https://ozon.ru/product/3423136706 (MC002/FMC002, 5-10 pcs)

**Issues**

* MC002/FMC002 adapters have an issue with data, D+/D- only work in one position. MC004 and MC007 are fine.
* The latest MC007 adapter is universal, so it can replace both MC002 and FMC002, depending on the soldering side.
* Note that MC002, MC004 and MC007 short MicroUSB ID pin to GND so just unsolder the ID pad if something goes wrong.

MC002 | MC004 | MC007 | MicroUSB
---|---|---|---
![mc002](https://github.com/user-attachments/assets/d1fc3939-e4cc-4190-8bf7-166964fa342a)|![mc004](https://github.com/user-attachments/assets/012ed566-569b-467f-852b-8ab27e4c255c)|![mc007](https://github.com/user-attachments/assets/cb6d95be-fdb3-45a0-88e3-5b97213a98b6)|![micro](https://github.com/user-attachments/assets/b52c1bb2-acc1-4219-ba95-17eb2520e72b)

I'd recommend buying MC002 (with the data issue), they are usually much cheaper.

## Devices

### YDKB

Moved to [[YDKB]].

### Logitech MX Master

Moved to [[MX Master]].

### Gamepads

Moved to [[Gamepads]].

### Miniware ES-120

Miniware ES-120 screwdriver. Left G right V. So MC002 is fine. Checked with a multimeter.

![](https://github.com/user-attachments/assets/2af2b1a2-4eb3-4cdd-bf4f-9bee7c3d07ce)
<br>_ES-120 charging port_

### Kindle Paperwhite

Generally all MicroUSB connectors are G-V, they are never cross-wired. Except Kindle Paperwhite.

![](https://github.com/user-attachments/assets/841066ba-7341-4fb2-af3a-9c30b27e4723)
<br>_Kindle Paperwhite charging port is reversed, needs FMC002, if it's even possible without handwiring (from [Aliexpress](https://aliexpress.com/item/1005006061270115.html))_

## Pinout

<!--
### 16-pin USB-C vs Micro USB 

See https://www.aliexpress.com/item/32840308311.html

![](https://i.imgur.com/o8kOyEo.jpg)
-->

### 16-pin USB-C vs Micro USB (macro)

![](https://i.imgur.com/Ix8WZAA.jpg)

### 6-pin USB-C connector

There were speculations about 6-pin USB-C connector. This connector is POWER ONLY, NO DATA!!!

![](https://i.imgur.com/CdgiX4f.jpg)

6-pin connector on Aliexpress: https://www.aliexpress.com/item/32885941456.html POWER AND CC ONLY, NO DATA PINS!

![](https://i.imgur.com/chY8hEl.jpg)

## References

* https://www.eevblog.com/forum/projects/type-c-in-micro-usb-footprint-(female-connectors)/
