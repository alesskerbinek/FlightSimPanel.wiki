The purpose of this unit is to simulate the aircraft master switches:

Requirements:

| No | Type | GPIOs used | Item | Function |
| --- | --- | --- | --- | --- |
| 1x | input | 1 | Pull/push button | Parking brake |
| 1x | input | 2 | Dual switch | Master switch |
| 1x | input | 4 (3) | 5 position KeyLock-Rotary | Ignition |
| 1x | input | 1 | Potentiometer | Panel brightnes |
| 1x | input | 1 | Rocker switch | Avionics Master |

For Master switches, Lights switches and Gear & Flaps units there could be two perpendicular PCB being hold together by detachable ladder connector like in the table below:

|  |  |  |  |  |  |  |  |  |  |  |  |
| -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- |
| + | G | + | + | G | + | + | G | + | + | G | + |
| 1 | G | 2 | 3 | G | 4 | 5 | G | 6 | 7 | G | 8 |

Commands:

* sim/flight_controls/brakes_toggle_regular          Toggle brakes regular effort.
* sim/flight_controls/brakes_toggle_max              Toggle brakes max effort.
* sim/flight_controls/brakes_regular                 Hold brakes regular.
* sim/flight_controls/brakes_max                     Hold brakes maximum.

* sim/electrical/battery_1_on                        Battery 1 on.
* sim/electrical/battery_1_off                       Battery 1 off.
* sim/electrical/generator_1_off                     Generator #1 off.
* sim/electrical/generator_1_on                      Generator #1 on.

* sim/magnetos/magnetos_off_1 | Magnetos off for engine #1.
* sim/magnetos/magnetos_left_1 | Magnetos left for engine #1.
* sim/magnetos/magnetos_right_1 | Magnetos right for engine #1.
* sim/magnetos/magnetos_both_1 | Magnetos both for engine #1.
* sim/starters/engage_starter_1 | Engage starter #1.

* sim/instruments/panel_bright_down                  Panel brightness down a bit.
* sim/instruments/panel_bright_up                    Panel brightness up a bit.
* sim/instruments/instrument_bright_down             Instrument brightness down a bit.
* sim/instruments/instrument_bright_up               Instrument brightness up a bit.

* sim/systems/avionics_on                            Avionics on.
* sim/systems/avionics_off                           Avionics off.

???:
* sim/flight_controls/left_brake | Hold brake left.
* sim/flight_controls/right_brake | Hold brake right.