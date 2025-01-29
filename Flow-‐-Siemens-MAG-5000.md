***
|||
| ---: | --- |
| **Component name** | Siemens MAG 5000 |
| **Function** | Turbidity measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/3256b76f-9658-4cf8-9663-d84df8c293a9" width=30%>
| **CM02 card required** | `CM02-Turbidity`|
| CM02 card image | <img src="https://github.com/user-attachments/assets/2f4e353f-6f76-4c44-af35-0806b15413de" width=30%> |

***
## Wiring & setup instructions
> Disconnect power from the CM02 before inserting cards.

> Card must be inserted in correct orientation and location. See [____].
[Subheading & intro]
The CM02 card to use is the FlowP-B card (flow pulse version B). This works by counting pulses from the flow meter, by default 100L (0.1m3) per pulse. The pulse must be more than 50 milliseconds long if you purchased your card before September 2024, or more than 25 milliseconds long if purchased since. This setting can be edited on the flow meter, by default the MAG 5000 is set to 66 milliseconds so will work "out of the box".

The manual for the MAG 5000 can be found [here](https://cache.industry.siemens.com/dl/files/683/109810683/att_1103281/v1/A5E02338368en_MAG_5000-6000_OI_en-US.pdf), and the wiring instructions start on page 38.

### 24V version (11 to 30V DC/11 to 24V AC) [Data in tables]
* Flow meter terminal 1 connect to positive (+)
* Flow meter terminal 2 connect to negative (-)
* Flow meter earth/ground connect to earth/ground

### 230V version (115 to 230V AC)
* Flow meter terminal L1 connect to line (live) (brown)
* Flow meter terminal N connect to neutral (blue)
* Flow meter terminal earth/ground connect to earth/ground

### Signal connections for either of the above
1. Flow meter terminal 56 connect to FlowP-B terminal S
2. Flow meter terminal 57 connect to FlowP-B terminal R

[clean images]
![Siemens MAG 5000 wiring](https://github.com/atlantic-pumps/CM02-wiki/blob/master/images/mag5000/Mag5000%20terminals.jpg)
![CM02 FlowP-B Card](https://github.com/atlantic-pumps/CM02-wiki/blob/master/images/mag8000/FlowP-B.jpg)