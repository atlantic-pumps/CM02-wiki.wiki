***
> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**

|||
| ---: | --- |
| **Component name** | Generic actuator e.g. agitator, pump|
| **Function** | Actuator on/off |
| **Component image** | NA
| **CM02 card required** | `CM02-SwitchOR`|
| **CM02 card wiring** | <img src="https://github.com/user-attachments/assets/3094a91d-916d-41d0-a0ee-a9e2925c254f" width=45%> |
|| Newer card versions also include a terminal for NC |


***
## Summary
This will provide a 0V contact relay output for items such as generators, AC contactors etc.. It also provides one input for feedback, e.g. overload trip. A low current 24V output is provided so that switches and 0V contacts can be connected between the two terminals.

`CM02-SwitchOR` and `CM02-SwitchOM` are both contactor on/off cards - `CM02-SwitchOR` uses a _relay_ and `CM02-SwitchOM` uses a _MOSFET_.\
`CM02-SwitchOR` is used by default because the power supply of the switched component is separate to the CM02 supply.\
`CM02-SwitchOM` is used for frequently switching applications such as solenoids.

### Electrical specification
* Switched output: 2.0A 250V AC / 30V DC
* Input: 3 – 30V DC +/- 5%
* Input sink current: up to 3mA
* Low current 24V output
* Clamp diodes on both input terminals to prevent damage from incorrect connections.

## Wiring & setup instructions
1. Feed the sensor cable through the appropriate gland in the CM02 enclosure.
2. Connect the wires from the actuator into the terminals on the card `CM02-SwitchOR`. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

| Connections | `CM02-SwitchOR` Terminals |
| :---: | :---:|
| Positive | NO |
| Negative | COM |
| Feedback input | Return |
| Output signal | Source|
|| NC (Newer cards only) |

3. Terminate all other wires that are unused to ensure they cannot cause shorting.
> [!NOTE]
> Actuator cards including the `CM02-SwitchOR` must be inserted in the correct position on the core board. This is for the CM02 to identify the correct output where more than one of the same card is installed. Refer to the card locations for [standard configurations](https://github.com/atlantic-pumps/CM02-wiki/wiki/Inputs-&-Outputs#standard-setup-configurations).
4. Insert the card into the card slot on the CM02 core board with the _cable towards the nearest, outer edge of the enclosure_.
5. Switch on the CM02.  The card will be automatically detected and the status of the input and output terminals be displayed on the CM02 core board screen and in the app.