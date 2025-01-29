***
|||
| ---: | --- |
| **Component name** | Siemens MAG 5000 |
| **Function** | Flow measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/28c5a8b4-cb3a-4931-ae2a-98d95eafd0e3" width=30%>
| **CM02 card required** | `FlowP-B`|
| CM02 card image | <img src="https://github.com/user-attachments/assets/51b4d5bc-a9ec-4b75-92c5-a39bacf31cd5" width=30%> |

***
## Summary
This card counts pulses from the flow meter. The default scaling is 100 litres (0.1 m3) per pulse.
> Note that the pulse duration from the flowmeter must be set to 25 milliseconds or greater. This can be viewed / modified in the flowmeter setup. By default, the factory setting is 66 milliseconds.
> The manual for the MAG 5000 can be found [here](https://cache.industry.siemens.com/dl/files/683/109810683/att_1103281/v1/A5E02338368en_MAG_5000-6000_OI_en-US.pdf). Refer to page 38 for wiring instructions.

## Wiring & setup instructions
> Disconnect power from the CM02 before inserting cards.

> Card must be inserted in correct orientation and location. See [____].
### 24V version (11-30V DC or 11-24V AC) [Data in tables]
| Flow meter terminal | Power supply terminal|
| :---: | :---: |
| 1 | + |
| 2 | - |
| Earth/Ground | Earth/Ground |

### 230V version (115 to 230V AC)
| Flow meter terminal | Power supply terminal|
| :---: | :---: |
| L1 | Line/Live (Brown) |
| 2 | Neutral (Blue) |
| Earth/Ground | Earth/Ground |

### Signal connections for either of the above
| Flow meter terminal | CM02 FlowP-B terminal|
| :---: | :---: |
| 56 | S |
| 57 | R |

[Diagram MAG 5000 terminals 24 V & 230V labelled]
[Diagram CM02 flow card terminals labelled
![Siemens MAG 5000 wiring](https://github.com/atlantic-pumps/CM02-wiki/blob/master/images/mag5000/Mag5000%20terminals.jpg)
![CM02 FlowP-B Card](https://github.com/atlantic-pumps/CM02-wiki/blob/master/images/mag8000/FlowP-B.jpg)