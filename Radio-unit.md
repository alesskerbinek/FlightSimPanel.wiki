The purpose of this unit is to simulate the Radio communication transceivers like:
* [KY 196A](https://www.aircraftspruce.eu/king-ky-196a-com-28v.htm) by Bendix King
* [TY 96](https://www.trig-avionics.com/product/stack-radio/) by Trig

<img src="https://raw.githubusercontent.com/alesskerbinek/FlightSimPanel/main/Docu/Resource/Trig_TY96.png" alt="Trig TY 96" width="600" />

Requirements:

| No | Type | Item | Function |
| --- | --- | --- | --- |
| 1x | input | Rotary Encoder with push button | Frequency select |
| 2x | input | Pushbuttons | Switch, Emergency |
| 4x | output | 3 Digit 7-segment display | Active and Standby frequency |

We can add additional potentiometer for Volume to achive symetric look. But it has to have some function (maybe volume value being changed on the standby frequency display) if Simulator does not support this command.