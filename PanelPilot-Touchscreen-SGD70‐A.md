***
|||
| ---: | --- |
| **Component name** | PanelPilot Touchscreen Display SGD70-A|
| **Function** | Customisable display and touchscreen input |
| **Component image** | <img src="https://github.com/user-attachments/assets/8e15314b-0b6c-4aa3-8d98-8e581f84c373" width=30%>
| **CM02 card required** | `CM02-PanelPilot` |
| CM02 card image | <img src="https://github.com/user-attachments/assets/3228efab-f5ba-46f6-b8e6-c24c14b650e8" width=30%> |

***
## Summary
This will connect a PanelPilot display to the CM02. The display can be used to display current system states and readings to the user and send inputs to the CM02 via the touchscreen. The display can be customised with features such as buttons, readings, images, control sequences & password protection.

> [!NOTE]
> Displays require programming by Atlantic Pumps before installation. PanelPilot displays are not ready to use from the factory.

### Electrical specification
* Power is supplied to the screen via the CM02. An additional power supply is not required.


## Wiring & setup instructions
> [!WARNING]
> Disconnect power from the CM02 before inserting cards.\
> Card must be inserted in correct orientation and location. See [____].
1. Confirm the PanelPilot screen has been programmed before installation.
2. Feed the cable from the screen through the appropriate gland in the CM02 enclosure.
3. Connect the wires from the screen into the terminals on the card. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

| Screen terminals | `CM02-PanelPilot` Terminals|
| :---: | :---:|
| TB1 VIN | + |
| TB4 A | A |
| TB4 B | B |
| TB1 0V | - |

4. Cut off all unused wires to prevent shorting.
5. Insert the card into a card slot on the CM02 core board with the cable terminals towards the nearest, outer edge of the enclosure.
6. Switch on the CM02.\
The screen card will be automatically detected. To confirm this, the EnviroHub Installer app will display the new connection on the home screen and the core board screen will add this to the cycling display of status updates.


<p align="center">
  <img width=40% src="https://github.com/user-attachments/assets/1f3752a9-4aba-4f87-82e0-75be652d05e0">
</p>

### Cable extension
The cable supplied with the Aqualabo turbidity sensor may not be long enough for the application and the cable recommended for any extension is EN50575. This will contain wire colour identification that matches the colours used in the sensor cable. This is preferable over H07 cable to avoid confusion with non-matching colours.

### Calibration
No calibration is required.

[Image showing turbidity readings on screen & app]