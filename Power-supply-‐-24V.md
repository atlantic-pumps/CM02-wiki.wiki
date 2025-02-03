***
|||
| ---: | --- |
| **Component name** | 24V Power Supply |
| **Function** | Connect 24DC power supply to CM02 |
| **Component image** | NA |
| **CM02 card required** | `CM02-PSU24`|
| CM02 card image | <img src="https://github.com/user-attachments/assets/730aeba4-9916-4184-9440-940f6eca2bb3" width=30%> |


***
## Summary
This card allows a 24V DC power supply to be connected to supply the CM02 and other connected cards with 24V DC and 3.3V DC.\
Overcurrent protection is included and the card will shutoff in case of overload. The fuse will auto-reset once the overload condition is removed.

### Electrical specification
* Input 24V DC +/- 5%
* Onboard e-fuse limits current to 1.8A continuous, up to 7A for a maximum of 25ms. 
* Output "24V" voltage is typically 0.4V to 0.9V lower than input voltage. This is because of the rectification which allows positive and negative supply to be connected either way around.

> [!NOTE]
> A power supply card is required for the CM02 to function.

## Wiring & setup instructions
> [!WARNING]
> Disconnect power from the CM02 before inserting cards.\
> Card must be inserted in correct orientation and location. See [____].
1. Feed the sensor cable through the appropriate gland in the CM02 enclosure.
2. Select a turbidity card (labelled `CM02-PSU24`)
3. Connect the wires from the turbidity sensor into the terminals on the card. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

| Connection | `CM02-PSU24` Terminals |
| :---: | :---:|
| 24V DC | 24V |
| 0V | - |

4. Insulate or remove any exposed length of the metal stranded sheath to prevent shorting.
5. Insert the --- card into a card slot on the CM02 core board with the cable towards the nearest, outer edge of the enclosure.
6. Switch on the CM02.  The  sensor will be automatically detected and will start reading -- -- . This will be displayed on the CM02 core board screen and in the app.

[Diagram showing card label]
[Diagram showing wiring]
[Image showing -- readings on screen & app]