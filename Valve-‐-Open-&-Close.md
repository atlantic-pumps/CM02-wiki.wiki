***
|||
| ---: | --- |
| **Component name** | Aqualabo turbidity sensor |
| **Function** | Turbidity measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/370ad68a-ab8d-47a3-bfd4-e26baa7b5677" width=30%>
| **CM02 card required** | `CM02-Valve24DC`|
| CM02 card image | <img src="https://github.com/user-attachments/assets/64e8041b-7cdd-4d0f-b6ad-3a8ff9acf9fd" width=30%> |


***
## Summary
This will connect a wide range of 24VDC actuated valves to be controlled by the CM02.

### Electrical specification
* Up to 24VDC 1.5A can be supplied via this card.
* A separate 24VDC supply is required direct to this card.

## Wiring & setup instructions
> [!WARNING]
> Disconnect power from the CM02 before inserting cards.

1. Feed the cable from the valve through the appropriate gland in the CM02 enclosure.
2. Connect the wires from the valve into the terminals on the `CM02-Valve24DC` card. Use a small flathead screwdriver to depress the orange tab on each terminal as the wires are inserted.

> [!NOTE]
> This card is compatible with a wide range of valves, each requiring different supplies & signals to actuate.Refer to the valve datasheet for wiring requirements.\  
24VDC supply to the valve may or may not be required. NO/NC connections to trigger the actuation may need to be positive or negative supply.

NC (normally closed) should be connected to the default state that the valve should take. If the valve should be 'open unless closed', then the `Open` from the valve should be connected to `NC` and the `Close` to `NO`. If the valve should be 'closed unless opened', then the connections should be reversed.


| Connection | `CM02-Valve24DC` Terminals |
| :---: | :---:|
| +24VDC supply |  +in 24VDC supply |
| 0VDC |  -in 24VDC supply |
| +V | + |
| 0V | - |
| `Open` or `Close` | NO |
| `Open` or `Close` | NC |
| `Fully Open` | FO |
| `Fully Closed` | FC |

4. Cut off any other unused wires to prevent shorting.
> [!NOTE]
> Actuator cards including the `CM02-Valve24DC` must be inserted in the correct position on the core board. This is to for the CM02 to identify the correct output where more than one of the same card is installed. Refer to the card locations for [standard configurations](https://github.com/atlantic-pumps/CM02-wiki/wiki/Inputs-&-Outputs#standard-setup-configurations).
5. Insert the valve card into a card slot on the CM02 core board with the cable towards the nearest, outer edge of the enclosure.
6. Switch on the CM02.\
The valve card will be automatically detected. To confirm this, the app will display the new valve on the home screen and the core board screen will add this valve to the cycling display of status updates.

<p align="center">
<img src="https://github.com/user-attachments/assets/b183c205-6e47-4174-bb40-dda8b1583892" width=50%>
</p>