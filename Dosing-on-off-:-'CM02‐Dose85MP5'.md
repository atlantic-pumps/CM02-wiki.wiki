***
> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**


|||
| ---: | --- |
| **Component name** | Stenner 85MP5 or other fixed dose rate pump |
| **Function** | Dosing pump on/off |
| **Component image** | <img src="https://github.com/user-attachments/assets/c7507650-3f75-44e1-bbf1-e9507d154723" width=30%>
| **CM02 card required** | `CM02-Dose85MP5` |
| **CM02 card wiring** | <img src="https://github.com/user-attachments/assets/df6e872b-07d6-4a26-bd7a-fca30ef00b1b" width=45%> <img width=3%> <img src="https://github.com/user-attachments/assets/4a160aac-d4ed-458c-bcdc-b4e98884248b"  width=45%> |



***
## Summary
**Two** 0V outputs to control relays to run **two** Stenner 85MP5 pumps. The relays should be wired with positive permanently applied.\
The CM02 core sends a dose rate instruction to the card and the card calculates the required duty cycle in three minute periods to output this dose rate.

## Wiring & setup instructions
1. Connect the pumps into the terminals on the `CM02-Dose85MP5` card.

| Connection | `CM02-Dose85MP5-A` Terminals |
| :---: | :---:|
| 0V pump relay 1 | 0V 1 |
| 0V pump relay 2 | 0V 2 |

| Connection | `CM02-Dose85MP5-B` Terminals |
| :---: | :---:|
| 24V pump relay 1 | 24V 1 |
| 0V pump relay 1 | 0V 1 |
| 24V pump relay 2 | 24V 2 |
| 0V pump relay 2 | 0V 2 |

2. Terminate unused wires to prevent shorting.
> [!NOTE]
> Actuator cards including the `CM02-Dose85MP5` must be inserted in the correct position on the core board. This is for the CM02 to identify the correct output where more than one of the same card is installed. Refer to the card locations for [standard configurations](https://github.com/atlantic-pumps/CM02-wiki/wiki/Inputs-&-Outputs#standard-setup-configurations).
3. Insert the card into the CM02 core board, with the _terminals towards the outer edge of the enclosure_.
4. Switch on the CM02 and check the card is shown on the cycling display on the core board screen.