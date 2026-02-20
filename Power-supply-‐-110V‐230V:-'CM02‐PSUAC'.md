***
> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**


|||
| ---: | --- |
| **Component name** | 110V-230V AC Power Supply |
| **Function** | Connect 110V or 230V AC power supply to CM02 |
| **Component image** | NA |
| **CM02 card required** | `CM02-PSUAC`|
| **CM02 card wiring** | <img src="https://github.com/user-attachments/assets/a5be52a1-5453-4de1-84e6-f4d77b53dcc3" width=40%> |


***
## Summary
This card allows a 110V to 230V AC power supply to be connected to supply the CM02 and other connected cards with 24V DC and 3.3V DC.
Overcurrent protection is included so the card will shutoff in case of overload with an auto-reset once the overload condition is removed.

### Electrical specification
* Input 100V AC minimum, 240V AC maximum
* Onboard e-fuse limits 3.3V current to 1.8A continuous.

> [!NOTE]
> A power supply card is required for the CM02 to function.

## Wiring & setup instructions
1. Feed the sensor cable through the appropriate gland in the CM02 enclosure.
2. Connect the wires from the turbidity sensor into the terminals on the `CM02-PSUAC` card.

| Connection | `CM02-PSUAC` Terminals |
| :---: | :---:|
| Live | L |
| Neutral | N |
| Earth/Ground | E |

3. Terminate all other wires that are unused to ensure they cannot cause shorting.
4. Insert the card into a card slot on the CM02 core board with the _cable towards the nearest, outer edge of the enclosure_.