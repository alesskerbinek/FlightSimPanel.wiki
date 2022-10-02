The purpose of this unit is to simulate the Radio communication transceivers like:
* [KY 196A](https://www.aircraftspruce.eu/king-ky-196a-com-28v.htm) by Bendix King
* [TY 96](https://www.trig-avionics.com/product/stack-radio/) by Trig

<img src="https://raw.githubusercontent.com/alesskerbinek/FlightSimPanel/main/Docu/Resource/Trig_TY96.png" alt="Trig TY 96" width="600" />
<img src="https://raw.githubusercontent.com/alesskerbinek/FlightSimPanel/main/Docu/Resource/Garmin-Radio.png" alt="Trig TY 96" width="600" />

Requirements:

| No | Type | Item | Function |
| --- | --- | --- | --- |
| 1x | input | Rotary Encoder with push button | Frequency select |
| 2x | input | Pushbuttons | Switch, Emergency |
| 4x | output | 3 Digit 7-segment display | Active and Standby frequency |
| 1x* | input | Rotary Encoder with push button | Volume |

`* optional`

Instead of rotary encoder we can add additional potentiometer for Volume. Check if Simulator support volume command, otherwise just change value on the standby frequency display. The left rotary press can have ON/OFF function.

DataRefs:
* sim/cockpit2/radios/actuators/com1_power	int	y	boolean	Com radio 1 off or on, 0 or 1.
* sim/cockpit2/radios/actuators/com2_power	int	y	boolean	Com radio 2 off or on, 0 or 1.
* sim/cockpit2/radios/actuators/com1_frequency_hz_833	int	y	hertz	Com radio 1 frequency, hz, supports 8.3 khz spacing
* sim/cockpit2/radios/actuators/com1_standby_frequency_hz_833	int	y	hertz	Com radio 1 standby frequency, hz, supports 8.3 khz spacing
* sim/cockpit2/radios/actuators/audio_volume_com1	float	y	[0..1]	Audio level (0 is off, 1 is max) for com1 audio
