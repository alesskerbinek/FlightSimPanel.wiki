### General 

The purpose of this unit is to simulate transponders like:
* [GTX 327 ](https://www.garmin.com/en-US/p/124) by Garmin
* [TT 31](https://www.trig-avionics.com/product/stack-transponder-2/) by Trig
* [KT 76C](https://www.seam-avionic.com/pdf/1br30nmppo.pdf) by Bendix King

<img src="https://raw.githubusercontent.com/alesskerbinek/FlightSimPanel/main/Docu/Resource/GTX328.png" alt="Garmin GTX 328" width="600" />

### Features

| No | Type | Item | Function |
| --- | --- | --- | --- |
| 1x | input | Rotary Encoder with push button | Squawk select |
| 6x | input | Pushbuttons | OFF, SBY, ON, ALT, IDENT, VFR |
| 1x | output | 4 Digit 7-segment display | Active Squawk |
| 1x | output | 3 Digit 7-segment display | Current mode |

# Functional description

Left (3 Digit) 7-segment display shows current mode. Right (4 Digit) 7-segment display shows selected squawk. 

Rotary knob changes squawk digit by digit. Pressing the rotary knob selects digit to edit.

SBY, ON, ALT buttons select corresponding mode.

OFF button only shows "OFF" characters on left display for the time the button is pressed. Is button is pressed long enough to detect long press, the unit turns off.

IDT button sends ident command to simulator. Characters "IDT" blink on left display for the time ident is being active.

VFR button sets squawk 2000. This can be configurable via [configuration protocol](Configuration-Protocol) in later versions.

IDEA: Instead of a rotary encoder we could add 10 numeric buttons, but that would require additional PCB.

### USed DataRefs and Commands

Datarefs:
* sim/cockpit2/radios/actuators/transponder_code	int	y	transponder_code	Current Transponder code (0000-7777)
* sim/cockpit2/radios/actuators/transponder_mode	int	y	enum	Transponder mode (off=0,stdby=1,on=2,test=3)
* sim/cockpit2/radios/indicators/transponder_id	int	n	bool	Whether we are squawking ident right now.

Commands:

* sim/transponder/transponder_off                    Transponder off.
* sim/transponder/transponder_standby                Transponder standby.
* sim/transponder/transponder_on                     Transponder on.
* sim/transponder/transponder_alt                    Transponder alt.

* sim/transponder/transponder_ident                  Transponder ID.

* sim/transponder/transponder_thousands_down         Transponder thousands down.
* sim/transponder/transponder_thousands_up           Transponder thousands up.
* sim/transponder/transponder_hundreds_down          Transponder hundreds down.
* sim/transponder/transponder_hundreds_up            Transponder hundreds up.
* sim/transponder/transponder_tens_down              Transponder tens down.
* sim/transponder/transponder_tens_up                Transponder tens up.
* sim/transponder/transponder_ones_down              Transponder ones down.
* sim/transponder/transponder_ones_up                Transponder ones up.