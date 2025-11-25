> [!NOTE]
> This page is in development.
***

|||
| ---: | --- |
| **Component name** | ProMinent Gamma XL dosing pump |
| **Function** | Chemical dosing |
| **Component image** | <img src="https://github.com/user-attachments/assets/43d1ab93-198c-4a0d-9ed1-a4ce5abb2c01" width=35%>
| **CM02 card required** | `CM02-ProMinentGXL`|
| **CM02 card wiring** | <img src="https://github.com/user-attachments/assets/6c790ea8-524c-4fea-90f5-98daa6bd3f54" width=45%> |

***
## Summary
This will control a Prominent Gamma XL dosing pump. The dose rate of the pump is controlled via this card and errors are outputted from the pump to the CM02 for: diaphragm rupture, no fluid in diaphragm (air lock or no chemical to dose) and a general error.

|||
| :---: | --- |
|C1.|[CM02 Wiring instructions](https://github.com/atlantic-pumps/CM02-wiki/wiki/Prominent-Gamma-XL-'CM02%E2%80%90ProMinentGXL'#wiring--setup-instructions)|
|C2.|[Pump wiring and settings]()|
|C3.|[Pump installation & operation]()|

## Wiring & setup instructions
> [!WARNING]
> Disconnect power from the CM02 before inserting cards.

1. Feed the pump cables through the appropriate glands in the CM02 enclosure.
2. Connect the wires from the sensor into the terminals on the `CM02-ProMinentGXL` card. The config IO port is the leftmost port on the pump. The external control port is the middle port on the pump.

| Port & Wire colour | `CM02-ProMinentGXL` Terminals |
| :---: | :---:|
| Config IO Brown | External Cont. Brn |
| Config IO White | External Cont. Wht |
| Config IO Blue| External Cont. Blu |
| Config IO Black | External Cont. Blk |
| Config IO Grey | External Cont. Gry |
| External Control Brown | Config Brn |
| External Control White | Config Wht |
| External Control Blue | Config Blu |
| External Control Black | Config Blk |

3. Terminate all other wires that are unused to ensure they cannot cause shorting.
4. Insert the CM02 card into a card slot on the CM02 core board with the cable towards the nearest, outer edge of the enclosure. If the pump is part of a standard configuration such as EnviroHub TU02, the card must be inserted in the correct position. Refer to [System configurations](https://github.com/atlantic-pumps/CM02-wiki/wiki/Inputs-&-Outputs#system-configurations) for more information.
5. Switch on the CM02.\
The card will be automatically detected. To confirm this, the EnviroHub installer app will display `dose 0.0l/hr` on the home screen and the core board screen will add this parameter to the cycling display of status updates.

## Pump wiring & Settings
<img width="453" height="475" alt="image" src="https://github.com/user-attachments/assets/a8507fec-74ac-45a4-8f4c-756a371dccbb" />

|Label | Function|
| :---: | --- |
| A | Header |
| B | Primary display |
| C | Secondary display |

| 1 | Press to select. Turn to scroll menus / change values |
| 2 | Previous page |
| 3 | Menu |
| 4 | Start/Stop (Stop overrides control signal inputs) |
| 5 | Priming button |


## Pump installation & Operation

