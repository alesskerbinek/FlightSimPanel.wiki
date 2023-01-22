## Units currently in development:
* [Radio](Radio-unit/)
* [VOR](VOR/)
* [ADF](ADF/)
* [XPNDR](XPNDR/)

Radio/VOR/ADF/XPNDR use same PCB with following inputs/outputs:
* 14 digit 7-segment-display (using 8 outputs for data bus and 4 for digit select), 
* 2 rotary encoders (6 inputs) and 3 tactile pushbuttons (3 inputs) or,
* 1 rotary encoder (3 inputs) and 6 buttons (6 inputs).
* 1 LED indicator for simulator connectivity status,
* 2 headers with power supply (5VDC and GND) and two additional data pins (F1 and F2) for daisy chaining.

## Ideas for the future:
* [Audio Panel](Audio-Panel/)
* [Autopilot](Autopilot/)
* [DME](DME/)
* [Master Switches](Master-Switches/)
* [Light Switches](Light-Switches/)
* [Gear & Flaps](Gear-Flaps/)
* [Fuel selector](Fuel-selector/)
* [Lever](Lever/) (throttle quadrant)
* [Annunciator Panel](Annunciator-Panel/)
* [Klixon Circuit Breakers replica](Circuit-Breakers/)

## General guidelines for designing new units
* Each unit has to serve it's purpose. It's not a goal to produce the identical look and feel as certified instruments. Each button, LED, display, etc. has to have function.
* Each unit has to be able to be used individually.
* Each unit has to be able to be used with any other unit or any number of other units.

## Technical details
* Each Unit has it’s own microcontroller which handles inputs and outputs and connects to WLAN network.
* Units communicates via WLAN with flight simulator software on separate network station.
* Communication from simulator to units is implemented using UDP broadcasts.
* Communication from units to simulator is implemented by sending UDP datagrams to FSS IP.
* Each unit has a header for programming and debugging. Unit can be optionally power supplied on that header.
* Each unit has separate header for power supply and two additional pins that can be used as GPIO, UART or I2C bus.
* Microcontrollers used on units are ESP32 (WROOM 32D) with build in antenna.
* Besides programming and I2C/UART port ESP32 has 21 GPIO pins that can be used for reading buttons, switches or driving LEDs, indicators.
* Production time configuration (Serial number, device type...) is configured using [configuration protocol](Configuration-Protocol) via programming/debug port.
* User configuration (WiFi access point parameters...) is configured using configuration protocol via programming/debug port.
* User friendlier PC software for user configuration might be developed.
* User configuration might be as well implemented by unit creating it's own access point and HTTP server serving configuration website.