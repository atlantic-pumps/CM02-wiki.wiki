***
> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**

|||
| ---: | --- |
| **Component name** | Generic actuator e.g. solenoid|
| **Function** | Actuator on/off |
| **Component image** | NA
| **CM02 card required** | `CM02-SwitchOM`|
| **CM02 card wiring** | <img src="https://github.com/user-attachments/assets/7ef2a27e-9d76-4386-a066-065a8b0f5192" width=45%> |


***
## Summary
A 24V DC switched relay output and an input for a feedback signal, e.g. overload trip, with a low current 24V output if required.

`CM02-SwitchOR` and `CM02-SwitchOM` are both contactor on/off cards - `CM02-SwitchOR` uses a **relay** and `CM02-SwitchOM` uses a **MOSFET**.
* Use `CM02-SwitchOR` by default because the power supply of the switched component is separate to the CM02 supply.\
* Use `CM02-SwitchOM` for frequently switching applications such as solenoids.

### Electrical specification
* Switched output: 24V, 1.8A (max 30V)
* Input: 3 – 30V DC +/- 5%
* Input sink current: up to 3mA
* Low current 24V output
* Clamp diodes on both input terminals to prevent damage from incorrect connections.
> [!NOTE]
> The maximum current is the total for the entire CM02 device. The total of all output currents should be kept well within this maximum.

## Wiring & setup instructions
1. Connect the actuator into the terminals on the `CM02-SwitchOM` card.

| Connections | `CM02-SwitchOM` Terminals |
| :---: | :---:|
| Switched 24V | +ve |
| 0V | -ve |
| Switch output | Return |
| Switch input | Source |

2. Terminate unused wires to prevent shorting.
> [!NOTE]
> Actuator cards including the `CM02-SwitchOM` must be inserted in the correct position on the core board. This is for the CM02 to identify the correct output where more than one of the same card is installed. Refer to the card locations for [standard configurations](https://github.com/atlantic-pumps/CM02-wiki/wiki/Inputs-&-Outputs#standard-setup-configurations).
3. Insert the card into the CM02 core board, with the _terminals towards the outer edge of the enclosure_.
4. Switch on the CM02 and check the card is shown on the cycling display on the core board screen.