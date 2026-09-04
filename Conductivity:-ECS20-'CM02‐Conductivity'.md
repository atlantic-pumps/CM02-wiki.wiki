***
> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**


|||
| ---: | --- |
| **Component name** | ECS20 conductivity probe |
| **Function** | Conductivity measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/68a901a8-0924-4720-88b5-65c1dcd8374b" width=35%>
| **CM02 card required** | `CM02-Conductivity`|
| **CM02 card wiring** | <img src="https://github.com/user-attachments/assets/601bbf91-2619-46c5-9b53-98f1589eff2d" width=45%> |

***
## Summary
Connect an ECS20 conductivity probe and output conductivity in microsiemens.

## Wiring & setup instructions
1. Connect the sensor into the terminals on the `CM02-Conductivity` card.

> [!WARNING]
> Take care to not confuse the two yellow wires. One is paired with a clear wire, one is individual.

| Wire colour | `CM02-Conductivity` Terminals |
| :---: | :---:|
| Green | Grn |
| Red | Red |
| Yellow (individual) | Yel |
| Blue | Blu |
| Clear | Clr |
| Yellow (paired) | Yel |
| Yellow Green | GND |

3. Terminate unused wires to prevent shorting.
4. Insert the card into the CM02 core board, with the _terminals towards the outer edge of the enclosure_.
5. Switch on the CM02 and check the card is shown on the cycling display on the core board screen.

### Calibration
No calibration is required.