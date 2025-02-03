***
|||
| ---: | --- |
| **Component name** | Vega Vegapuls C21 radar level sensor |
| **Function** | Distance / Depth measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/3712b424-e61b-4eb2-a318-e2f4d836c5cc" width=30%>
| **CM02 card required** | `CM02-VegapulsC21`|
| CM02 card image | <img src="https://github.com/user-attachments/assets/090bb7a0-045e-4d44-88e6-8d11f4ec4845" width=30%> |


***
## Summary
This will connect a _Vega Vegapuls C21 radar level sensor_ to the CM02 and give the distance from the sensor in millimetres.  This can be displayed on the Senteos online portal with an offset to show tank level, river height or another physical value.

## Wiring & setup instructions
> [!WARNING]
> Disconnect power from the CM02 before inserting cards.\
> Card must be inserted in correct orientation and location. See [____].
1. Feed the turbidity sensor cable through the appropriate gland in the CM02 enclosure.
2. Select a turbidity card (labelled `CM02-VegapulsC21`)
3. Connect the wires from the sensor into the terminals on the card. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

| Wire colour | `CM02-VegapulsC21` Terminals |
| :---: | :---:|
| Blue | Blue |
| Brown | Brn |
| Black | Blk |

4. Insulate or remove any exposed length of the metal stranded sheath to prevent shorting.
5. Insert the turbidity card into a card slot on the CM02 core board with the cable towards the nearest, outer edge of the enclosure.
6. Switch on the CM02.\
The card will be automatically detected. To confirm this, the installer app will display the new parameter on the home screen and the core board screen will add this parameter to the cycling display of status updates.

### Calibration
No calibration is required.

[Diagram showing card label]
[Diagram showing wiring]
[Image showing readings on screen & app]