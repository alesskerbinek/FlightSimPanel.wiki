# General

* Each Unit has it’s own Unit Controller (UC) which handles inputs and outputs and communicates with the main console controller.
* The Main Console Controller (MCC) establishes WiFi AccessPoint to which Simulator (software on PC) sends UDP packets with flight data.
* MCC acts as a HID (Human interface device) and is connected to the PC with a USB cable.
* USB is at the same time the source of power for the whole Console.
* MCC might need to be constructed by two individual microcontrollers. One handling Access Point and the other HID.
* Microcontrollers used on MCC and UCs might be ESP32 (WROOM 32D)
* Communication between MCC and UCs might be I2C. Where MCC acts as master and polls data from UCs.Polling rate should be at least 10ms. At 10 slave units this means each units is polled every 100ms (10 Hz).
* Communication between MCC and UCs might as well be wireless (BT or WiFi?) This should improve the communication speed and simplify the protocol (two way simultaneous comm). MCC should probably act as TCP/UDP Server.
* You can probably use the same PCB for Radio, VOR, ADF and XPNDR. And another one for Audio panel and Autopilot.
* Audio/AP: 14x btn (8 input), 15x LED (4 output), 2x potentiometer (2 input) or 2x rotary encoder (6 input).
* Com/Nav/Adf/Xpndr: 14x7segment digit (12 output), 2x rotary encoder (6 input) + 3 btn (3 input) or 1x rotary encoder (3 input) + 6 btn (6 input)
* For switch/gear units there could be two perpendicular PCB being hold together by detachable ladder connector like in the table below:

|  |  |  |  |  |  |  |  |  |  |  |  |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| + | G | + | + | G | + | + | G | + | + | G | + |
| 1 | G | 2 | 3 | G | 4 | 5 | G | 6 | 7 | G | 8 |

# Hardware

## Housing
* Sides of the housing contain holes for combining units together. On one side there is an (oval?) hole and on the other hot melt insert nut.
* For bolting we use thumbscrews.
* There will probably need to be different raster of holes for vertical and horizontal direction. For units that can be oriented in both directions (fuel?) we can use oval holes or multiple holes. 

## PCB

### TESTING
<pre>
POWER SUPPLY    OK
PROGRAMMING     OK
SW   1 - 5      OK
7SEG 1 - 12     OK
ROTARY ENC 1    OK
ROTARY ENC 2    
SW   6 - 8      OK (remove C3 & C4)
POTENTIOMETER 1 NOT REQ 
POTENTIOMETER 2 OK (remove C3 & C4, replace R11-R14 to extend range*)
</pre>


## Components

HEADERS & PINS KITS
* https://www.aliexpress.com/item/32734473032.html (2x1€)
* https://www.aliexpress.com/item/1005001489545874.html (3.50€)
* https://www.aliexpress.com/item/32865507705.html (4.50€)

THUMBSCREWS
* https://www.aliexpress.com/item/1005003360727479.html (9€)

NUTS

Square Nut
* https://www.aliexpress.com/item/4000830906539.html (6€)
* https://www.aliexpress.com/item/1005003784236184.html (10€)

Brass Hot Melt Insert Knurled Nut
* https://www.aliexpress.com/item/1005003582355741.html (3.50€)
* https://www.aliexpress.com/item/1005003204237600.html (2€)

SMD TACTILE PUSH BUTTON
* [https://www.aliexpress.com/item/1005003041891179.html](https://www.aliexpress.com/item/1005003041891179.html?spm=a2g0o.productlist.0.0.92c64e8fQaSzxJ&algo_pvid=a4a76a72-9918-41a8-8fa5-37678fa06077&algo_exp_id=a4a76a72-9918-41a8-8fa5-37678fa06077-21&pdp_ext_f=%7B%22sku_id%22%3A%2212000023407710891%22%7D&pdp_npi=2%40dis%21EUR%212.72%212.45%21%21%21%21%21%402101e9cf16594737045321389e33e8%2112000023407710891%21sea)

PUSHBUTTON WITH LED
* https://www.aliexpress.com/item/1005004333287974.html
* https://www.aliexpress.com/item/33058529397.html
* https://www.aliexpress.com/item/1005002524202126.html

BUTTON HATS
* https://www.aliexpress.com/item/4000190635328.html
* https://www.aliexpress.com/item/4000190572901.html
* https://www.aliexpress.com/item/4000190580086.html
* https://www.aliexpress.com/item/4000197431518.html

SCROLL WHEEL & ENCODER
* https://www.aliexpress.com/item/1005003742426118.html (7.5€)
* https://www.aliexpress.com/item/1005002782111347.html (3€)

LEDs
* [https://www.aliexpress.com/item/1005003810382519.html](https://www.aliexpress.com/item/1005003810382519.html?spm=a2g0o.productlist.0.0.1d13176bKjwFPp&algo_pvid=25491b14-45ea-47fe-ae06-14d1acb1baab&algo_exp_id=25491b14-45ea-47fe-ae06-14d1acb1baab-0&pdp_ext_f=%7B%22sku_id%22%3A%2212000027242795603%22%7D&pdp_npi=2%40dis%21EUR%21%211.44%21%21%210.71%21%21%402101d64d16572648426165674e7559%2112000027242795603%21sea) (2)

SWITCH
Rocker Switch
* https://www.aliexpress.com/item/1005004608011059.html (21x15)
* https://www.aliexpress.com/item/1005002816746500.html (15x10)
* https://www.aliexpress.com/item/10000279516190.html (narrow)
* https://www.aliexpress.com/item/10000283864446.html (double)

One side spring return momentary toggle switch the other side fixed ON OFF (ON) (FLAPS)
* https://www.aliexpress.com/item/32882093174.html (2€)

1Pc SH T8014B-U2HBQ Long Flat Handle SPDT 3Pin Mini Toggle Switch ON-OFF-MOM One Side Momentary 3 Position (FLAPS)
* [https://www.aliexpress.com/item/1005001299462812.html](https://www.aliexpress.com/item/1005001299462812.html?spm=a2g0o.productlist.0.0.63ec21c23Yie9e&algo_pvid=50056137-c0ee-405e-a058-7aa4f25d8513&algo_exp_id=50056137-c0ee-405e-a058-7aa4f25d8513-7&pdp_ext_f=%7B%22sku_id%22%3A%2212000015623763726%22%7D&pdp_npi=2%40dis%21EUR%21%211.6%21%21%21%21%21%402103255a16588337913883471e31eb%2112000015623763726%21sea) (2€)

SH T80-T Series Round Top Anti-mishandling Locking Lever 6.35mm Panel Mount Mini Toggle Switch  (LANDING GEAR)
* [https://www.aliexpress.com/item/4000392737042.html](https://www.aliexpress.com/item/4000392737042.html?spm=a2g0o.productlist.0.0.667d6c021XlXfy&algo_pvid=9d07cb69-92b6-4673-9ce3-6a88083ab687&algo_exp_id=9d07cb69-92b6-4673-9ce3-6a88083ab687-37&pdp_ext_f=%7B%22sku_id%22%3A%2210000001605352119%22%7D&pdp_npi=2%40dis%21EUR%21%212.42%21%21%21%21%21%402101d91e16588340453801930e69d8%2110000001605352119%21sea) (3€)

Push Pull Switch (CARB HEAT)
* [https://www.aliexpress.com/item/32965889555.html](https://www.aliexpress.com/item/32965889555.html?spm=a2g0o.productlist.0.0.11a07f64asTF1L&algo_pvid=0eacdc04-93ba-40d7-92bc-796d4f75aa99&algo_exp_id=0eacdc04-93ba-40d7-92bc-796d4f75aa99-6&pdp_ext_f=%7B%22sku_id%22%3A%2266540447751%22%7D&pdp_npi=2%40dis%21EUR%21%211.25%21%21%21%21%21%4021031a5516588377402968263e8a35%2166540447751%21sea) (2€)
* [https://www.aliexpress.com/item/4000829758601.html](https://www.aliexpress.com/item/4000829758601.html?spm=a2g0o.productlist.0.0.56196c0cdLOz8Z&algo_pvid=7cb93713-876f-4316-ad2f-9c68e09b334e&algo_exp_id=7cb93713-876f-4316-ad2f-9c68e09b334e-21&pdp_ext_f=%7B%22sku_id%22%3A%2210000008678685345%22%7D&pdp_npi=2%40dis%21EUR%21%213.91%21%21%21%21%21%402101d64d16588376491884473e6a5a%2110000008678685345%21sea) (8€)

ROTARY 4 POSITION (FUEL)
* https://www.aliexpress.com/item/1005003375061990.html (4.50€)

SLIDE SWITCH FOR KLIXON REPLICA
* https://www.aliexpress.com/item/32721440534.html
* https://www.aliexpress.com/item/4000030382277.html
* https://www.aliexpress.com/item/32917612962.html

KNOBS
* [https://www.aliexpress.com/item/1005001507847814.html](https://www.aliexpress.com/item/1005001507847814.html?spm=a2g0o.detail.1000014.30.29ad2ffbO25C9l&gps-id=pcDetailBottomMoreOtherSeller&scm=1007.40050.281175.0&scm_id=1007.40050.281175.0&scm-url=1007.40050.281175.0&pvid=699228cd-e66d-4339-a49e-0898e126aed7&_t=gps-id:pcDetailBottomMoreOtherSeller,scm-url:1007.40050.281175.0,pvid:699228cd-e66d-4339-a49e-0898e126aed7,tpp_buckets:668%232846%238115%232000&pdp_ext_f=%7B%22sku_id%22%3A%2212000016400443623%22%2C%22sceneId%22%3A%2230050%22%7D&pdp_npi=2%40dis%21EUR%21%210.38%21%21%21%21%21%402101d1b816588289895531238e4fda%2112000016400443623%21rec) (10 / 1.50€)
* [https://www.aliexpress.com/item/32952809385.html](https://www.aliexpress.com/item/32952809385.html?spm=a2g0o.productlist.0.0.62b94992TvjyFl&algo_pvid=d6acdf0b-c709-489f-b66e-77a64dfecb96&algo_exp_id=d6acdf0b-c709-489f-b66e-77a64dfecb96-53&pdp_ext_f=%7B%22sku_id%22%3A%2212000029278791390%22%7D&pdp_npi=2%40dis%21EUR%21%2112.77%21%21%21%21%21%402101e9d216588292682188183e2cae%2112000029278791390%21sea) (6 / 14€)
* [https://www.aliexpress.com/item/1005003045275299.html](https://www.aliexpress.com/item/1005003045275299.html?spm=a2g0o.detail.1000014.15.2854433b3ksku6&gps-id=pcDetailBottomMoreOtherSeller&scm=1007.40050.281175.0&scm_id=1007.40050.281175.0&scm-url=1007.40050.281175.0&pvid=c0c819d2-1caf-4f6e-bd64-44aeb3d94780&_t=gps-id:pcDetailBottomMoreOtherSeller,scm-url:1007.40050.281175.0,pvid:c0c819d2-1caf-4f6e-bd64-44aeb3d94780,tpp_buckets:668%232846%238115%232000&pdp_ext_f=%7B%22sku_id%22%3A%2212000023427555333%22%2C%22sceneId%22%3A%2230050%22%7D&pdp_npi=2%40dis%21EUR%21%211.79%21%21%21%21%21%402101d1b816588294033118589e4fda%2112000023427555333%21rec) (10 / 3.50€)
* [https://www.aliexpress.com/item/1005001965647421.htmla](https://www.aliexpress.com/item/1005001965647421.html?spm=a2g0o.productlist.0.0.39f51673cUmoGx&algo_pvid=e5718820-032f-4976-b7a4-7c99a7a6177e&algo_exp_id=e5718820-032f-4976-b7a4-7c99a7a6177e-7&pdp_ext_f=%7B%22sku_id%22%3A%2212000018256469411%22%7D&pdp_npi=2%40dis%21EUR%21%210.78%21%21%21%21%21%402101d68d16588297736726413edf1e%2112000018256469411%21sea) (10 / 5€)
* [https://www.aliexpress.com/item/1005001688368100.html](https://www.aliexpress.com/item/1005001688368100.html?spm=a2g0o.detail.1000060.1.6fc871e4jvqXgQ&gps-id=pcDetailBottomMoreThisSeller&scm=1007.13339.274681.0&scm_id=1007.13339.274681.0&scm-url=1007.13339.274681.0&pvid=cbd975db-3b53-40ba-9575-c93ed39c2932&_t=gps-id:pcDetailBottomMoreThisSeller,scm-url:1007.13339.274681.0,pvid:cbd975db-3b53-40ba-9575-c93ed39c2932,tpp_buckets:668%232846%238115%232000&pdp_ext_f=%7B%22sku_id%22%3A%2212000017138618749%22%2C%22sceneId%22%3A%223339%22%7D&pdp_npi=2%40dis%21EUR%21%210.44%21%21%21%21%21%402101d1b816588298018038667e4fda%2112000017138618749%21rec) (10 / 2.50€)
* https://www.aliexpress.com/item/1005004292555655.html (10 / 4€)

DISPLAY
* https://www.aliexpress.com/item/32831330282.html

# Software

TBD (coding conventions)

Check:
* https://realsimcontrol.com/archive/code_archive.html
* https://questions.x-plane.com/20760/where-can-i-get-x-plane-11-complete-udp-protocol
* https://github.com/nasa/XPlaneConnect/wiki/Network-Information
* https://www.youtube.com/watch?v=vatcDu-r04s
* https://www.nuclearprojects.com/xplane/senddata.shtml
* https://developer.x-plane.com/article/pluginsandobjects/ - CMND
* https://developer.x-plane.com/2009/04/datarefs-vs-commands-iii-what-is-my-command-doing/
* https://www.siminnovations.com/xplane/dataref/index.php
* https://simvim.com/index.html
* https://realsimcontrol.com/index.html