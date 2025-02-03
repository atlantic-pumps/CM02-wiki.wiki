***
|||
| ---: | --- |
| **Component name** | Aqualabo turbidity sensor |
| **Function** | Turbidity measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/e2b16203-3eba-4c6d-be91-f7148e9bcc06" width=30%>
| **CM02 card required** | `CM02-Valve24DC`|
| CM02 card image | <img src="https://github.com/user-attachments/assets/64e8041b-7cdd-4d0f-b6ad-3a8ff9acf9fd" width=30%> |


***
## Summary
This will connect a wide range of 24VDC actuated valves to be controlled by the CM02.\

### Electrical specification
* Up to 24VDC 1.5A can be supplied via this card.
* A separate 24VDC supply is required direct to this card.

## Wiring & setup instructions
> [!WARNING]
> Disconnect power from the CM02 before inserting cards.\
> Card must be inserted in correct orientation and location. See [____].
1. Feed the cable from the valve through the appropriate gland in the CM02 enclosure.
2. Connect the wires from the valve into the terminals on the `CM02-Valve24DC` card. Use a small flathead screwdriver to depress the orange tab on each terminal as the wires are inserted.\


> [!NOTE]
> This card is compatible with a wide range of valves, each requiring different supplies & signals to actuate.Refer to the valve datasheet for wiring requirements. \ 
24VDC supply to the valve may or may not be required. NO/NC connections to trigger the actuation may need to be positive or negative supply.


| Connection | `CM02-Valve24DC` Terminals |
| :---: | :---:|
| +24VDC supply |  +in 24VDC supply |
| 0VDC |  -in 24VDC supply |
| +V | + |
| 0V | - |
| `Open` or `Close` | NO |
| `Open` or `Close` | NC |
| 'Fully Open` | FO |
| `Fully Closed` | FC |

4. Cut off all other unused wire colours and insulate or remove any exposed length of the metal stranded sheath to prevent shorting.
5. Insert the turbidity card into a card slot on the CM02 core board with the cable towards the nearest, outer edge of the enclosure.
6. Switch on the CM02.\
The turbidity card will be automatically detected. To confirm this, the installer app will display the new parameter on the home screen and the core board screen will add this parameter to the cycling display of status updates.

<p align="center">
  <img width=40% src="https://github.com/user-attachments/assets/1f3752a9-4aba-4f87-82e0-75be652d05e0">
</p>

### Cable extension
The cable supplied with the Aqualabo turbidity sensor may not be long enough for the application and the cable recommended for any extension is EN50575. This will contain wire colour identification that matches the colours used in the sensor cable. This is preferable over H07 cable to avoid confusion with non-matching colours.

### Calibration
No calibration is required.

[Image showing turbidity readings on screen & app]