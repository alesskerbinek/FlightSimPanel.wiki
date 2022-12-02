## Units currently in development:
* [Radio](Radio-unit/)
* [VOR](VOR/)
* [ADF](ADF/)
* [XPNDR](XPNDR/)

Radio/VOR/ADF/XPNDR use same PCB with following inputs/outputs:
* 14 digit 7-segment-display (using 8 outputs for data bus and 4 for digit select), 
* 2 rotary encoders (6 inputs) and 3 tactile pushbuttons (3 inputs) or,
* 1 rotary encoder (3 inputs) and 6 buttons (6 inputs).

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
* Each Unit has it’s own Unit Controller (UC) which handles inputs and outputs and communicates with the main console controller.
* The Main Console Controller (MCC) establishes WiFi AccessPoint to which Simulator (software on PC) sends UDP packets with flight data.
* MCC acts as a HID (Human interface device) and is connected to the PC with a USB cable.
* USB is at the same time the source of power for the whole Console.
* MCC might need to be constructed by two individual microcontrollers. One handling Access Point and the other HID.
* Microcontrollers used on MCC and UCs are ESP32 (WROOM 32D)
* Besides programming and I2C port ESP32 has 21 GPIO pins that can be used for reading buttons, switches or driving LEDs, indicators.
* Communication between MCC and UCs might be I2C. Where MCC acts as master and polls data from UCs.Polling rate should be at least 10ms. At 10 slave units this means each units is polled every 100ms (10 Hz).
* Communication between MCC and UCs might as well be wireless (BT or WiFi?) This should improve the communication speed and simplify the protocol (two way simultaneous comm). MCC should probably act as TCP/UDP Server.
* There is another architectural option with no MCC. In such case UCs connects to same WiFi as Simulator which broadcasts UDP datagrams directly to UCs. UCs send datagrams to simulator to perform actions. X-Plane supports this. Check Software part.
* You can probably use the same PCB for Radio, VOR, ADF and XPNDR. And another one for Audio panel and Autopilot.
* Audio/AP: 14x btn (8 input), 15x LED (4 output), 2x potentiometer (2 input) or 2x rotary encoder (6 input).