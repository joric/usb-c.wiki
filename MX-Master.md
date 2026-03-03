## Batteries

You can replace a stock battery with a 3-wire 582535 battery. You can even put a large 2-pin 2000 mAh 103450 (10 mm tall) battery there if you remove the battery holder (mouse weight would be about 170g total). 3-rd wire (ID/NTC) can be emulated with 10k resistor to ground (t~25C). Nokia BL-5C batteries fit the stock battery holder, but the mouse doesn't close.

600 mAh 582535 (3-wire) | Nokia BL-5C (does not close) | 2000 mAh 103450 (no holder)
---|---|---
![mx-master-600mah](https://github.com/user-attachments/assets/f8000d12-581f-4198-b3b5-ca656d029d57)|![mx-master-bl-06](https://github.com/user-attachments/assets/0a340330-57b4-4142-ab9a-a220cc097699)|![mx-master-2000mah](https://github.com/user-attachments/assets/180d2aee-48d0-4d4f-a8fa-43363a89a190)

* https://www.reddit.com/r/logitech/comments/1psu169/mx_master_3_battery_replacement_diy_guide/

Note that mice have different connectors, MX Master 1 uses a side-rail lateral connector (possibly DF59):

MX Master 1 (Hirose DF59 1.25mm) | MX Master 2 (JST ZH 1.5 mm)
---|---
![mx-master-1](https://github.com/user-attachments/assets/141bfe9d-9fa4-4d1f-9f56-4140f4abbf33)|![mx-master-2](https://github.com/user-attachments/assets/7174e32f-8bea-4662-a536-2bdb9c08341d)

## Switches

I use Kailh Silent Red (tactile) but their quality has deteriorated in recent batches (maybe I got fake ones). Red ones have 10m lifespan and 0.74N actuation, yellow ones have 20m lifespan and 0.55N actuation (too weak for a mouse).

* https://www.reddit.com/r/MouseReview/comments/1giwe6g/regarding_kailh_silent_dot_reds_and_yellows/
* https://www.kailhswitch.com/micro-switches/mouse-micro-switches/quiet-mute-micro-switches.html (datasheet)

Huano Silent (brown ones, with yellow or white stem) are both linear (may feel tactile but travel is 2x longer than on Kailh), the only difference is durability. _Lifespan is different and nothing else. Yellow: 20M clicks. White: 10M clicks._

* https://www.reddit.com/r/MouseReview/comments/1k4f78j/whats_the_difference_between_yellow_and_white/
* https://www.bilibili.com/read/cv26572311/ article about how shitty Huano switches feel (Chinese)

Kailh Silent (tactile) | Huano Silent (linear) | Kailh LP (4.3 sanded to 3.5 mm)
---|---|--
![kailh_silent_yellow](https://github.com/user-attachments/assets/c5db88ad-192d-403b-8273-188d4ec69432)|![huano_silent](https://github.com/user-attachments/assets/1a6abea6-970d-4369-873b-0ed46f2348cb)|![middle button](https://github.com/user-attachments/assets/93bbb57e-6093-42b5-bd25-2d05094c7b66)

Middle button apparently can be made from Kailh silent low-profile mouse switch (4.3 mm needs sanding down to 3.5 mm). The post is about MX Vertical but the switch looks the same.

* https://www.reddit.com/r/logitech/comments/1lfsov0/why_on_earth_doesnt_the_mx_vertical_have_silent/o3qnrjl/
* https://www.reddit.com/r/MouseReview/comments/18s8526/mx_vertical_with_silent_clicks/o3qotct/

_I just did the silent switches mod last night, and loving it. I used the Kailh silent switches (red dot, 7.3mm height) to replace left and right click, and a shorter 4.3mm to replace the middle button under the scroll wheel. The new switch is still 0.8mm taller than the original so I had to sand down the part of plastic that hits the switch. That's super easy as there is plenty of material to sand and you can even try sanding a bit more or less to customize the travel._

## Ribbon Cables

The main MX Master ribbon cable is prone to tearing and delamination. You can buy a replacement on AliExpress, or simply cut the damaged end and remove the top insulation layer with a hot soldering iron - no knife needed. It’s quick and easy. See: https://youtu.be/YpEF-2W0WMU

![ribbon](https://github.com/user-attachments/assets/97101e0f-5460-492b-a987-511ad1395fac)


## USB-C

### Aliexpress

<img width="307" height="197" alt="image" src="https://github.com/user-attachments/assets/14b3ac7b-fd20-46a7-a48a-9d437c945ca9" />

There are plenty, and you can buy just 2 pcs for a test, they work great. Reversed (V at left) are too rare to bother.

* https://aliexpress.com/item/1005010560300623.html (2 pcs)
* https://aliexpress.com/wholesale?SearchText=MicroUSB+TypeC+Adapter+Board (Search)

Looks like MC002 and all prior adapters have an issue with D+/D-, it only works in one position, see comments on [ozon](https://www.ozon.ru/product/10-sht-adapternaya-plata-m85k-microusb-na-type-c-dlya-samostoyatelnogo-remonta-i-3423136761/). MC007 does not have this data issue, so look for MC007: https://aliexpress.com/wholesale?SearchText=MC007

Note that MC002, MC004 and MC007 all have ID pin connected to GND so try disconnecting ID if something goes wrong.

MC002 | MC004 | MC007 | MicroUSB
---|---|---|---
![mc002](https://github.com/user-attachments/assets/d1fc3939-e4cc-4190-8bf7-166964fa342a)|![mc004](https://github.com/user-attachments/assets/012ed566-569b-467f-852b-8ab27e4c255c)|![mc007](https://github.com/user-attachments/assets/cb6d95be-fdb3-45a0-88e3-5b97213a98b6)|![micro](https://github.com/user-attachments/assets/b52c1bb2-acc1-4219-ba95-17eb2520e72b)


### Apolonia

USB-C conversion kit for Logitech MX master 1/2. Closed source, designed by https://www.apolonia.co.uk
 
* https://www.apolonia.co.uk/posts/MxMaster/
* https://www.tindie.com/products/33549/ $10
* https://www.elecrow.com/mx-master-usb-c-conversion-kit.html $15

Front | Back
---|---
![back](https://github.com/user-attachments/assets/c79c8da9-5ee8-4579-8c0d-c66c4c05f9a2)|![front](https://github.com/user-attachments/assets/cee5b0ec-f9f8-405c-b042-c7ed712969cb)


You would have to cut the original PCB and solder the adapter to GND and 5V points. 

You NEED pull-down resistors because C-C cables don't provide 5V without them.


* Video: https://youtu.be/7H0c4LIKN6c

![Screenshot 2025-05-07 150259](https://github.com/user-attachments/assets/34b2b75c-7f78-4913-9cc4-c73de692fec6)

You could also try adding a bigger battery. https://www.reddit.com/r/electronics/comments/bzxi4o/i_added_a_usbc_connector_and_a_bigger_battery_to/

_google "603443 battery" and you should find tons like it_

### 6-pin USB-C

There's a DIY way by Solderking @ youtube, just scrape MicroUSB traces off and solder 6-pin USB with wires.

* Video: https://youtu.be/OCmTeMQsZTc

![Screenshot 2025-05-07 172159](https://github.com/user-attachments/assets/f4663a1c-1313-4ebf-8165-353a34a1c24d)

You don't really have to scrape off the traces just use kapton tape to cover them before soldering.
