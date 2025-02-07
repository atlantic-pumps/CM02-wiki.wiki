***
|||
| ---: | --- |
| **Component name** | Stenner 85MP5 or other fixed dose rate pump |
| **Function** | Dosing pump on/off |
| **Component image** | <img src="https://github.com/user-attachments/assets/c7507650-3f75-44e1-bbf1-e9507d154723" width=30%>
| **CM02 card required** | `CM02-Dose85MP5` |
| CM02 card image | <img src="https://github.com/user-attachments/assets/6d072903-6181-4891-b64c-1bc7a962c02b" width=30%> |

***
## Summary
This provides two 0V outputs for controlling solid state relays which in turn control Stenner 85MP5 pumps. The relays should be wired with positive permanently applied.\
The required dose rate is sent to the card, and the card outputs calculates the required duty cycle for each three minute period to achieve the desired dose rate.

## Wiring & setup instructions
> [!WARNING] 
> Disconnect power from the CM02 before inserting cards.\

1. Feed the sensor cable through the appropriate gland in the CM02 enclosure.
2. Connect the wires from the turbidity sensor into the terminals on the `CM02-Dose85MP5` card. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

| Connection | `CM02-Dose85MP5` Terminals |
| :---: | :---:|
| 0V pump relay 1 | 0V 1 |
| 0V pump relay 2 | 0V 2 |

3. Cut off all other wires that are unused and ensure they cannot cause shorting.
> [!NOTE]
> Actuator cards including the `CM02-Dose85MP5` must be inserted in the correct position on the core board. This is to for the CM02 to identify the correct output where more than one of the same card is installed. Refer to the card locations for [standard configurations](https://github.com/atlantic-pumps/CM02-wiki/wiki/Inputs-&-Outputs#standard-setup-configurations).
4. Insert the card into the card slot on the CM02 core board with the cable towards the nearest, outer edge of the enclosure.
5. Switch on the CM02.  The card will be automatically detected and the status of each 0V output will start displaying on the CM02 core board screen and in the app.

![CM02-Dose85MP5_front_wired_sml](https://github.com/user-attachments/assets/df6e872b-07d6-4a26-bd7a-fca30ef00b1b)

[Diagram showing card wiring]
