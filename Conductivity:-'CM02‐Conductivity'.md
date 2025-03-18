> [!NOTE]
> This page is in development.

***
|||
| ---: | --- |
| **Component name** | ECS20 conductivity probe |
| **Function** | Conductivity measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/68a901a8-0924-4720-88b5-65c1dcd8374b" width=35%>
| **CM02 card required** | `CM02-Conductivity`|
| **CM02 card wiring** | <img src="https://github.com/user-attachments/assets/601bbf91-2619-46c5-9b53-98f1589eff2d" width=45%> |

***
## Summary
This will connect an ECS20 conductivity probe to the CM02 and output conductivity in microsiemens.

## Wiring & setup instructions
> [!WARNING]
> Disconnect power from the CM02 before inserting cards.

1. Feed the sensor cable through the appropriate gland in the CM02 enclosure.
2. Connect the wires from the sensor into the terminals on the `CM02-Conductivity` card. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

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

3. Terminate all other wires that are unused to ensure they cannot cause shorting.
4. Insert the turbidity card into a card slot on the CM02 core board with the cable towards the nearest, outer edge of the enclosure.
5. Switch on the CM02.\
The redox card will be automatically detected. To confirm this, the installer app will display the new parameter on the home screen and the core board screen will add this parameter to the cycling display of status updates.

### Calibration
No calibration is required.