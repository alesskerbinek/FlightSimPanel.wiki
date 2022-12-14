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

Left two 3 Digit 7-segment display are used for showing active frequency and right two for standby frequency. The frequency is shown in MMM.KKK format (three digits for MHz part and three digits for kHz part) to support 8.33 kHz channels.



Instead of rotary encoder we can add additional potentiometer for Volume. Check if Simulator support volume command, otherwise just change value on the standby frequency display. The left rotary press can have ON/OFF function.

### Used DataRefs and Commands

| Unit | Type | Direction | String | Function |
| --- | --- | --- | --- | --- |
| Com 1 | DataRef | Read & Write | sim/cockpit2/radios/actuators/com1_frequency_hz_833 | Read active frequency and set Emergency frequency |
| Com 1 | DataRef | Read | sim/cockpit2/radios/actuators/com1_standby_frequency_hz_833 | Read standby frequency |
| Com 1 | Command | Write | sim/radios/com1_standy_flip | Flip active and standby frequency |
| Com 2 | DataRef | Read & Write | sim/cockpit2/radios/actuators/com2_frequency_hz_833 | Read active frequency and set Emergency frequency |
| Com 2 | DataRef | Read | sim/cockpit2/radios/actuators/com2_standby_frequency_hz_833 | Read standby frequency |
| Com 2 | Command | Write | sim/radios/com2_standy_flip | Flip active and standby frequency |

Check DataRefs:
* sim/cockpit2/radios/actuators/com1_power	int	y	boolean	Com radio 1 off or on, 0 or 1.
* sim/cockpit2/radios/actuators/com2_power	int	y	boolean	Com radio 2 off or on, 0 or 1.
* sim/cockpit2/radios/actuators/audio_volume_com1	float	y	[0..1]	Audio level (0 is off, 1 is max) for com1 audio
* sim/cockpit2/radios/actuators/audio_volume_com1
* sim/cockpit2/radios/actuators/audio_volume_com2
* sim/operation/sound/master_volume_ratio
* sim/operation/sound/radio_volume_ratio


