***
|||
| ---: | --- |
| **Component name** | Generic actuator e.g. solenoid|
| **Function** | Actuator on/off |
| **Component image** | NA
| **CM02 card required** | `CM02-SwitchOM`|
| CM02 card image | <img src="https://github.com/user-attachments/assets/e1628d75-8cf5-4871-a415-ea6e680a0599" width=30%> |

***
## Summary
This will provide a 24V DC switched output. It also provides one input for feedback, e.g. overload trip.\
The maximum switched output is 1.8A 250V AC / 30V DC. The input can accept voltages of 3-30V DC and is high impedance pulled down. A low current 24V output is provided so that switches and 0V contacts can be connected between the two terminals.\
`CM02-SwitchOR` and `CM02-SwitchOM` are similar cards. `CM02-SwitchOR` should be used by default because it has a separate power supply unlike the `CM02-SwitchOM` so the total current that can be switched by the CM02 is not limited by the supply to the CM02 core board. `CM02-SwitchOM` should be used for frequently switching applications such as solenoids.

> [!NOTE]
> The maximum current is the total for the entire CM02. Keep all outputs well within this maximum 1.80 A.

### Electrical specification
* Input: 3 – 30V DC +/- 5%
* Input sink current: up to 3mA
* Output current: up to 1.8A
* Both input terminals feature clamp diodes to limit damage when incorrectly connected.

## Wiring & setup instructions
> [!WARNING]
> Disconnect power from the CM02 before inserting cards.

1. Feed the sensor cable through the appropriate gland in the CM02 enclosure.
2. Connect the wires from the actuator into the terminals on the card `CM02-SwitchOM`. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

| Connections | `CM02-SwitchOM` Terminals |
| :---: | :---:|
| Switched 24V | +ve |
| 0V | -ve |
| Feedback input | Return |
| Output signal | Source |

3. Terminate all other wires that are unused to ensure they cannot cause shorting.
> [!NOTE]
> Actuator cards including the `CM02-SwitchOM` must be inserted in the correct position on the core board. This is for the CM02 to identify the correct output where more than one of the same card is installed. Refer to the card locations for [standard configurations](https://github.com/atlantic-pumps/CM02-wiki/wiki/Inputs-&-Outputs#standard-setup-configurations).
4. Insert the card into the card slot on the CM02 core board with the _cable towards the nearest, outer edge of the enclosure_.
5. Switch on the CM02.  The card will be automatically detected and the status of the input and output terminals be displayed on the CM02 core board screen and in the app.

<p align="center">
<img src="https://github.com/user-attachments/assets/62a16b06-f603-40ec-a038-bfb5365a3b00" width=40%>
</p>