***
> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**


|||
| ---: | --- |
| **Component name** | 24V Power Supply |
| **Function** | Connect 24DC power supply to CM02 |
| **Component image** | NA |
| **CM02 card required** | `CM02-PSU24`|
| **CM02 card wiring** | <img src="https://github.com/user-attachments/assets/99d6b67b-55d1-47a6-9d35-646464c184e1" width=45%> <img width=3%>
<img src="https://github.com/user-attachments/assets/eb53b4e6-65a9-4a1a-b092-d18ad3b66d8e" width=45%> |


***
## Summary
To connect a 24V DC supply to the CM02 to provide the device with 24V DC and 3.3V DC.\
Reverse voltage rectification is included. Overcurrent protection is also included so the card will shutoff in case of overload with an auto-reset once the overload condition is removed.

### Electrical specification
* Input 24V DC +/- 5%
* Onboard e-fuse limits current to 1.8A continuous, up to 7A for a maximum of 25ms. 
* Output voltage is typically 0.4V - 0.9V lower than input voltage due to voltage loss through rectification.

> [!NOTE]
> A power supply card is required for the CM02 to function.

## Wiring & setup instructions
2. Connect the power supply into the terminals on the `CM02-PSU24` card.

| Connection | `CM02-PSU24` Terminals |
| :---: | :---:|
| 24V DC | 24V |
| 0V | - |

2. Terminate unused wires to prevent shorting.
3. Insert the card into the CM02 core board, with the _terminals towards the outer edge of the enclosure_.
4. Switch on the CM02 and check the card is shown on the cycling display on the core board screen.