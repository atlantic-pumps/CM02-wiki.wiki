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
Reverse voltage rectification is included. Overcurrent protection is also included so the card will shutoff in case of overload with an auto-reset once the overload condition is removed.

### Electrical specification
* Input 24V DC +/- 5%
* Onboard e-fuse limits current to 1.8A continuous, up to 7A for a maximum of 25ms. 
* Output voltage is typically 0.4V - 0.9V lower than input voltage due to voltage loss through rectification.

> [!NOTE]
> A power supply card is required for the CM02 to function.

## Wiring & setup instructions
> [!WARNING]
> Disconnect power from the CM02 before inserting cards.

1. Feed the sensor cable through the appropriate gland in the CM02 enclosure.
2. Connect the wires from the turbidity sensor into the terminals on the `CM02-PSU24` card. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

| Connection | `CM02-PSU24` Terminals |
| :---: | :---:|
| 24V DC | 24V |
| 0V | - |

3. Terminate all other wires that are unused to ensure they cannot cause shorting.
4. Insert the card into a card slot on the CM02 core board with the _cable towards the nearest, outer edge of the enclosure_.
5. Switch on the CM02. The supply voltage will be displayed on the CM02 core board screen and in the app.

<p align="center">
<img src="https://github.com/user-attachments/assets/99d6b67b-55d1-47a6-9d35-646464c184e1" width=40%>
</p>