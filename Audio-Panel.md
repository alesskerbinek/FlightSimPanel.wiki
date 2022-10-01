The purpose of this unit is to simulate the Audio panel like:
* [GMA 340](https://www.garmin.com/sl-SI/p/93) by Garmin
* [AeroPanel 100](https://www.bendixking.com/en/products/audio/audio-panels-accessories/aeropanel) by Bendix King
* [TMA 45](https://www.trig-avionics.com/product/audio-panel/) by Trig


Requirements:

| No | Type | Item | Function |
| --- | --- | --- | --- |
| 11 | input | Buttons | MKR MUTE, TX 1/2, RX 1/2, NAV1, NAV2, DME, ADF1, ADF2, MKR |
| 10+3 | output | LEDs | Marker |
| 1 | input | Potentiometer | Volume |

We can add additional potentiometer for Volume to achive symetric look. But it has to have some function.

X-Plane supports 8 audio channels that can be monitored or muted: COM1/2, NAV 1/2, ADF 1/2, DME, and markers: [planecommand.com/commands/](https://planecommand.com/commands/)

Datarefs:
* audio_selection_com1
* audio_selection_com2
* audio_selection_nav1
* audio_selection_nav2
* audio_selection_adf1
* audio_selection_adf2
* audio_dme_enabled
* audio_marker_enabled
* marker_audio_working
* etc. (there is more)

[developer.x-plane.com/datarefs/](https://developer.x-plane.com/datarefs/)

Commands:

* sim/audio_panel/transmit_audio_com1                Transmit audio: COM1.
* sim/audio_panel/transmit_audio_com2                Transmit audio: COM2.
* sim/audio_panel/monitor_audio_com1                 Monitor audio: COM1.
* sim/audio_panel/monitor_audio_com2                 Monitor audio: COM2.
* sim/audio_panel/monitor_audio_nav1                 Monitor audio: NAV1.
* sim/audio_panel/monitor_audio_nav2                 Monitor audio: NAV2.
* sim/audio_panel/monitor_audio_adf1                 Monitor audio: ADF2.
* sim/audio_panel/monitor_audio_adf2                 Monitor audio: ADF2.
* sim/audio_panel/monitor_audio_dme                  Monitor audio: DME.
* sim/audio_panel/monitor_audio_mkr                  Monitor audio: MKR.

* sim/annunciator/marker_beacon_mute                 Mute marker beacons.

NEEDS INCOMING DATA TO SHOW WHAT IS CURRENTLY ENABLED !!!!!!!!!!!!!!!!!!!

???:
* sim/audio_panel/transmit_audio_com1
* sim/audio_panel/transmit_audio_com2
* sim/audio_panel/monitor_audio_com1_off | on | toggle
* sim/audio_panel/monitor_audio_com2_off | on | toggle
* sim/audio_panel/monitor_audio_nav1_off | on | toggle
* sim/audio_panel/monitor_audio_nav2_off | on | toggle
* sim/audio_panel/monitor_audio_adf1_off | on | toggle
* sim/audio_panel/monitor_audio_adf2_off | on | toggle
* sim/audio_panel/monitor_audio_dme_off | on | toggle
* sim/audio_panel/monitor_audio_mkr_off | on | toggle
* sim/annunciator/marker_beacon_mute_or_off
* sim/annunciator/marker_beacon_sens_hi
* sim/annunciator/marker_beacon_sens_lo

[siminnovations.com/xplane/command/](http://siminnovations.com/xplane/command/)