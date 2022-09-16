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