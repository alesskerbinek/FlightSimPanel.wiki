The purpose of this unit is to simulate the aircraft master switches:

Requirements:

| No | Type | Item | Function |
| --- | --- | --- | --- |
| 1x | input | Pull/push button | Parking brake |
| 1x | input | Dual switch | Master switch |
| 1x | input | 5 position KeyLock-Rotary | Ignition |
| 1x | input | Potentiometer | Panel brightnes |
| 1x | input | Rocker switch | Avionics Master |

For Master switches, Lights switches and Gear & Flaps units there could be two perpendicular PCB being hold together by detachable ladder connector like in the table below:

|  |  |  |  |  |  |  |  |  |  |  |  |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| + | G | + | + | G | + | + | G | + | + | G | + |
| 1 | G | 2 | 3 | G | 4 | 5 | G | 6 | 7 | G | 8 |

Commands:
* sim/magnetos/magnetos_off_1 | Magnetos off for engine #1.
* sim/magnetos/magnetos_left_1 | Magnetos left for engine #1.
* sim/magnetos/magnetos_right_1 | Magnetos right for engine #1.
* sim/magnetos/magnetos_both_1 | Magnetos both for engine #1.
* sim/starters/engage_starter_1 | Engage starter #1.
* sim/systems/avionics_on | off | Avionics on/off.
* sim/electrical/generator_1_off | on | Generator #1 off/on.
* sim/electrical/battery_1_on | off | Battery 1 on/off.
* sim/instruments/panel_bright_up | down | Panel brightness up/down a bit.
* sim/instruments/instrument_bright_up | down | Instrument brightness up/down a bit.
* sim/flight_controls/left_brake | Hold brake left.
* sim/flight_controls/right_brake | Hold brake right.