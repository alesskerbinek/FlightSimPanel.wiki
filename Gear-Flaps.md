The purpose of this unit is to simulate the aircraft landing gear and flaps selector:

Requirements:

| No | Type | Item | Function |
| --- | --- | --- | --- |
| 1x | input | Toggle switch with lever lock | Gear position selector |
| 4x | output | LEDs | Nose, left, right, warning |
| 1x | input | Toggle switch with 3 positions and spring return | Flaps selector |
| 1x | output | 10 LED stripe indicator | Flaps position |
| 1x | input | Pull/push button | Carburetor heat |


Commands:
* sim/flight_controls/flaps_up | Flaps up a notch.
* sim/flight_controls/flaps_down | Flaps down a notch.
* sim/flight_controls/landing_gear_down | Landing gear down.
* sim/flight_controls/landing_gear_up | Landing gear up.
* sim/flight_controls/landing_gear_emer_on | Landing gear emergency override down.
* sim/flight_controls/landing_gear_emer_off | Landing gear emergency override off.
* sim/engines/carb_heat_off | Carb heat off.
* sim/engines/carb_heat_on | Carb heat on.

WE NEED SOMEHOW TO KNOW WHAT IS THE STATUS OF GEAR AND FLAPS FOR INDICATORS.

For Carb Heat we can send the command every couple of seconds to avoid mismatch between switch position and status in x-plane.
