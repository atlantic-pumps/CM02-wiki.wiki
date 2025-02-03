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
This will connect an Aqualabo turbidity sensor to the CM02 and give a reading in NTU.

## Wiring & setup instructions
> [!WARNING]
> Disconnect power from the CM02 before inserting cards.\
> Card must be inserted in correct orientation and location. See [____].
1. Feed the turbidity sensor cable through the appropriate gland in the CM02 enclosure.
2. Select a turbidity card (labelled `Turbidity`)
3. Connect the wires from the turbidity sensor into the terminals on the card. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

| Wire colour | `Turbidity` Terminals|
| :---: | :---:|
| Black | Black |
| White | White |
| Green | Green |
| Red | Red |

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