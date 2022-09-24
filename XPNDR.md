The purpose of this unit is to simulate transponders like:
* [GTX 327 ](https://www.garmin.com/en-US/p/124) by Garmin
* [TT 31](https://www.trig-avionics.com/product/stack-transponder-2/) by Trig
* [KT 76C](https://www.seam-avionic.com/pdf/1br30nmppo.pdf) by Bendix King

<img src="https://raw.githubusercontent.com/alesskerbinek/FlightSimPanel/main/Docu/Resource/GTX328.png" alt="Garmin GTX 328" width="600" />

Requirements:

| No | Type | Item | Function |
| --- | --- | --- | --- |
| 1x | input | Rotary Encoder with push button | Squawk select |
| 6x | input | Pushbuttons | OFF, SBY, ON, ALT, IDENT, VFR |
| 1x | output | 4 Digit 7-segment display | Active Squawk |
| 1x | output | 3 Digit 7-segment display | Current mode |

Instead of a rotary encoder we could add 10 numeric buttons, but that would require additional PCB.
