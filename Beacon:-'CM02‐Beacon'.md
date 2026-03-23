***
> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**

|||
| ---: | --- |
| **Component name** | Werma Tricolour Beacon 24V DC |
| **Function** | Beacon status alerts |
| **Component image** | <img src="https://github.com/user-attachments/assets/63e304ee-7284-424d-9777-bb4538de24a8" width=30%>
| **CM02 card required** | `CM02-Beacon`|
| **CM02 card wiring** | <img src="https://github.com/user-attachments/assets/aa66b753-d136-4b01-abf5-30e79fc5e32a" width=45%> |

***
## Summary
This will connect the Werma midi or mini tricolour 24V DC beacon to the CM02 for alerting purposes.

### Electrical specification
* This card will supply 24V DC and up to 135mA to the Werma beacon.
* Outputs polyfused at 500mA.

## Wiring & setup instructions
**Connect the beacon for 'tricolour' operation.**

1. Feed the cable from the beacon through the appropriate gland in the CM02 enclosure.
2. Connect the wires from the valve into the terminals on the `CM02-Beacon` card. Use a small flathead screwdriver to depress the orange tab on each terminal as the wires are inserted.

| Connection | `CM02-Beacon` Terminals |
| :---: | :---:|
| X0 | X0 |
| X1 | X1 |
| X2 | X2 |

3. Terminate any other unused wires to prevent shorting.
4. Insert the valve card into a card slot on the CM02 core board with the cable towards the nearest, outer edge of the enclosure.
5. Switch on the CM02. The beacon card will be automatically detected and the status of the beacon will be shown on the Senteos portal and on the app.