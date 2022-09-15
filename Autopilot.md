The purpose of this unit is to simulate the autopilot controllers like:
* [GMC 507](https://www.garmin.com/en-US/p/600047) by Garmin

Requirements:

| No | Type | Item | Function |
| --- | --- | --- | --- |
| 2x | input | Rotary Encoders with push button | HDG and ALT/VSI |
| 1x | input | Scrolling Encoder | Trim |
| 12x | input | Pushbuttons | HDG, NAV, APR, BC/TRK; AP, FD, LVL, YD; ALT, VS, IAS, VNAV |
| 11x* | output | LEDs | HDG, NAV, APR, BC/TRK; AP, FD, YD; ALT, VS, IAS, VNAV |

LEDs are optional. Maybe we don't need it because there is already autopilot annunciator panel in Baron 58, however to make it more general and to support additional airplanes it would be useful to add the LEDs as well.

We need to discuss whether we add button for BC or TRK. Check [planecommand.com/commands/](https://planecommand.com/commands/) and confirm with X-Plane 11 interface for supported modes!

### PCB

* 15 LED outputs via 2 3to8 decoders (4 outputs, same as NavCom)
* 14 Button inputs via 2 8to3 priority encoders (6 inputs)
* 3 rotary encoders - 2 rotary, 1 scroll (6 inputs)
* LEDs are square through hole
* Buttons are standard 5x5mm or 12x12mm modified for SMD mounting
* Technically there is same schematics but different PCB for Autopilot and AudioPanel

