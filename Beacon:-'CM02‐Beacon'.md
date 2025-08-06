***
|||
| ---: | --- |
| **Component name** | Werma Tricolour Beacon 24V DC |
| **Function** | Beacon status alerts |
| **Component image** | <img src="https://github.com/user-attachments/assets/3629ba02-2ac4-4e53-87ca-949f51427576" width=30%>
| **CM02 card required** | `CM02-Beacon`|
| **CM02 card wiring** | <img src="https://github.com/user-attachments/assets/b183c205-6e47-4174-bb40-dda8b1583892" width=45%> |

***
## Summary
This will connect the Werma midi or mini tricolour 24V DC beacon to the CM02 for alerting purposes.

### Electrical specification
* This card will supply 24V DC and up to 135mA to the Werma beacon.
* Outputs polyfused at 500mA.

## Wiring & setup instructions
> [!WARNING]
> Disconnect power from the CM02 before inserting cards.

1. Feed the cable from the beacon through the appropriate gland in the CM02 enclosure.
2. Connect the wires from the valve into the terminals on the `CM02-Beacon` card. Use a small flathead screwdriver to depress the orange tab on each terminal as the wires are inserted.

| Connection | `CM02-Beacon` Terminals |
| :---: | :---:|
| X1 | X1 |
| X2 | X2 |
| X3 | X3 |

3. Terminate any other unused wires to prevent shorting.
4. Insert the valve card into a card slot on the CM02 core board with the cable towards the nearest, outer edge of the enclosure.
5. Switch on the CM02. The beacon card will be automatically detected and the status of the beacon will be shown on the Senteos portal and on the app.