***
|||
| ---: | --- |
| **Component name** | In-Situ RDOBlue probe |
| **Function** | Dissolved Oxygen measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/8a4125e2-63be-4748-a3ef-fb2ddf4d6f42" width=30%>
| **CM02 card required** | `CM02-RDOBlue`|
| CM02 card image | <img src="https://github.com/user-attachments/assets/05bb0709-8fcd-4d4f-b636-9cb0c1566c12" width=30%> |

***
## Summary
This will connect an In-Situ RDOBlue probe to the CM02 and give readings of dissolved oxygen concentration and dissolved oxygen saturation.

## Wiring & setup instructions
> [!WARNING] 
> Disconnect power from the CM02 before inserting cards.\
> Card must be inserted in correct orientation and location. See [____].
1. Feed the turbidity sensor cable through the appropriate gland in the CM02 enclosure.
2. Select a turbidity card (labelled `CM02-RDOBlue`)
3. Connect the wires from the turbidity sensor into the terminals on the card. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

| Wire colour | `CM02-RDOBlue` Terminal|
| :---: | :---:|
| Black | Black |
| Blue | Blue |
| Green | Green |
| Red | Red |

4. Cut off the unused earth cable and ensure it cannot cause shorting. It has no purpose in this application.
5. Insert the turbidity card into a card slot on the CM02 core board with the cable towards the nearest, outer edge of the enclosure.
6. Switch on the CM02.\
The dissolved oxygen card will be automatically detected. To confirm this, the installer app will display the new parameter on the home screen and the core board screen will add this parameter to the cycling display of status updates.
### Calibration
No calibration is required.

[Diagram showing card label]
[Diagram showing wiring]
[Image showing DO readings on screen & app]