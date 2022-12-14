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

Left two 3 Digit 7-segment display are used for showing active frequency and right two for standby frequency. The frequency is shown in MMM.KKK format (three digits for MHz section and three digits for kHz section) to support 8.33 kHz channels.

Right rotary changes standby frequency, clicking changes between MHz and kHz sections.

Left rotary changes volume setting and momentarily shows volume value instead of stand by frequency. After timeout (2s), stand by frequency is shown again. If rotating right rotary while volume value is displayed, it shows stand by frequency instead.

Right rotary long press turns unit on/off.

Hardware supports adding potentiometer instead of left rotary encoder (for volume). Check PCB schematics for which components must be removed as well. Then potentiometer is used as voltage divider and it's value can be read with  ESP32 native ADC. In such case the software has to modified as well of course.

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


