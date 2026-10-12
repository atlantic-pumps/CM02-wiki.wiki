***
> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**


|||
| ---: | --- |
| **Component name** | Actuated valve 24VDC |
| **Function** | Valve actuation |
| **Component image** | <img src="https://github.com/user-attachments/assets/370ad68a-ab8d-47a3-bfd4-e26baa7b5677" width=30%>
| **CM02 card required** | `CM02-Valve24DC`|
| **CM02 card wiring** | <img src="https://github.com/user-attachments/assets/b183c205-6e47-4174-bb40-dda8b1583892" width=45%> <img width=3%> <img src="https://github.com/user-attachments/assets/3ece0756-50f4-450b-801d-d5743a9a0c18" width=45%> |


***
## Summary
Connect a wide range of 24VDC actuated valves.

### Electrical specification
* Up to 24VDC 1.5A can be supplied via this card.
* A separate 24VDC supply is required direct to this card.
* Positive or negative switching.

## Wiring & setup instructions
1. Connect the valve into the terminals on the `CM02-Valve24DC` card.

> [!NOTE]
> This card is compatible with a wide range of valves, each requiring different supplies & signals. Refer to the valve datasheet for wiring requirements.\
> 24VDC supply to the valve may or may not be required. NO/NC connections to trigger the actuation may require positive or negative supply.

NC (normally closed) should be connected to the default state that the valve should take. If the valve should be 'open unless closed', then the `Open` from the valve should be connected to `NC` and the `Close` from the valve to `NO`. If the valve should be 'closed unless opened', then the connections should be reversed.

### Default connections (including EFMB valves)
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

### Connection to J4C valves
Valve card switch or jumper on the "positive" setting.
| Connection | `CM02-Valve24DC` Terminals |
| :---: | :---:|
| +24VDC supply |  +in 24VDC supply |
| 0VDC |  -in 24VDC supply |
| Black plug pin 1 | + |
| Grey plug pin 1 | - |
| Grey plug pin 2 | NC |
| Grey plug pin 3 | NO |
| Black plug pin 3 | FO |
| Black plug pin 2 | FC |





4. Set the jumper (or toggle switch on rev A) to either `Positive` or `Negative`, dependent upon whether the valve requires positive or negative supply.
5. Terminate any other unused wires to prevent shorting.
> [!NOTE]
> Actuator cards including the `CM02-Valve24DC` must be inserted in the correct position on the core board. This is for the CM02 to identify the correct output where more than one of the same card is installed. Refer to the card locations for [standard configurations](https://github.com/atlantic-pumps/CM02-wiki/wiki/Inputs-&-Outputs#standard-setup-configurations).
4. Insert the card into the CM02 core board, with the _terminals towards the outer edge of the enclosure_.
5. Switch on the CM02 and check the card is shown on the cycling display on the core board screen.