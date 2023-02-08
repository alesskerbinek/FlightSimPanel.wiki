# Production instructions

Instructions for producing the individual [unit](Units) can be found on the separate pages:
* [Radio, VOR, ADF and XPNDR - production](NavCom---production)
* [AudioPanel - production](AudioPanel---production)
* [Autopilot - production](Autopilot---production)

# Serial numbers allocation

Each unit has to have assigned an unique serial number (SN). 

To provide more transparent administration the serial numbers are divided into different ranges depending on the type of device. 

Valid SN values are between 1 and 2^32-1. 

0 is NOT a valid SN. 

SN 999 and lower are reserved for prototypes and are not being registered or tracked anywhere.

| Device | SN range |
|--|--|
| All prototypes | 1-999 |
| NavCom* | 1000-1999 |
| Autopilot | 2000-2999 |
| AudioPanel | 3000-3999 |

\* NavCom units (Com, Nav, Adf, Xpndr) all share the same range.

IMPORTANT: Each unit produced for any other purpose than development and testing has to be entered in the table below.

| SN | Type | Subtype | Production date |
|--|--|--|--|
| 1000 | NavCom | Nav 1 | 2022-12-06 |
| 1001 | NavCom | Xpndr | 2022-12-06 |
| 1002 | NavCom | Adf 1 | 2022-12-24 |
| 1003 | NavCom | Com 1 | 2023-02-08 |
| 1004 | NavCom | Nav 2 | 2023-02-08 |

