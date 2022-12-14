The purpose of this unit is to simulate the ADF receivers like:
* [KR 87](https://www.bendixking.com/en/products/nc/navigation-and-communication/kr-87) by Bendix King

<img src="https://raw.githubusercontent.com/alesskerbinek/FlightSimPanel/main/Docu/Resource/KR87.png" alt="King KR 87" width="600" />

KR 87 Manual: http://www.aeroclub-nuernberg.de/pdf-neu/ADF_KR_87.pdf

Requirements:

| No | Type | Item | Function |
| --- | --- | --- | --- |
| 1x | input | Rotary Encoder with push button | Frequency select |
| 3x | input | Pushbutton | Switch, FLT/TMR, SET/RST |
| 2x | input | Pushswitch | ADF, BFO |
| 2x | output | 4 Digit 7-segment display | Active and Standby frequency |

Commands:

* sim/radios/power_adf1_dn                           Power ADF1 dn.
* sim/radios/power_adf1_up                           Power ADF1 up.
* sim/radios/adf1_power_mode_0                       ADF 1 off.
* sim/radios/adf1_power_mode_1                       ADF 1 antenna.
* sim/radios/adf1_power_mode_2                       ADF 1 on.
* sim/radios/adf1_power_mode_3                       ADF 1 tone.
* sim/radios/adf1_power_mode_4                       ADF 1 test.
* sim/radios/adf1_standy_flip                        ADF 1 flip standby.
* sim/radios/actv_adf1_tens_down                     ADF active 1 tens down.
* sim/radios/actv_adf1_tens_up                       ADF active 1 tens up.
* sim/radios/actv_adf1_ones_down                     ADF active 1 ones down.
* sim/radios/actv_adf1_ones_up                       ADF active 1 ones up.
* sim/radios/actv_adf1_hundreds_thous_down           ADF active 1 hundreds and thousands down.
* sim/radios/actv_adf1_hundreds_thous_up             ADF active 1 hundreds and thousands up.

* same for stby

* same for adf2