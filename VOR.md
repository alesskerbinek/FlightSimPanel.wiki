The purpose of this unit is to simulate the VOR/LOC receivers like:
* [KN 53](https://www.bendixking.com/en/products/nc/navigation-and-communication/kn-53) by Bendix King
* [GNC 255](https://www.garmin.com/en-US/p/102764) by Garmin

Requirements:

| No | Type | Item | Function |
| --- | --- | --- | --- |
| 2x | input | Rotary Encoders with push button | Frequency and OBS |
| 1x | input | Pushbutton | Switch |
| 4x | output | 3 Digit 7-segment display | Active and Standby frequency |

Right rotary changes standy by frequency, clicking changes between MHz and kHz sections. Left rotary changes OBS setting and momentarily shows OBS value instead of standy frequency. Clicking left rotary toggles between OBS and standy frequency display. After timeout (5s) standby frequency is shown (or maybe not???). If rotating right rotary while OBS value displayed, show standby frequency instead.

Or maybe the left rotary press has ON/OFF function?
