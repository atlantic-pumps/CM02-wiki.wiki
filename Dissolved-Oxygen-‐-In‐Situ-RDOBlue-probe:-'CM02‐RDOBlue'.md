***
> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**

|||
| ---: | --- |
| **Component name** | In-Situ RDOBlue probe |
| **Function** | Dissolved Oxygen measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/8a4125e2-63be-4748-a3ef-fb2ddf4d6f42" width=30%>
| **CM02 card required** | `CM02-RDOBlue`|
| **CM02 card wiring** | <img src="https://github.com/user-attachments/assets/426566e0-ff8f-491c-96a3-761cbb5ffa70" width=45%> <img width=3%> <img src="https://github.com/user-attachments/assets/1baf2043-c952-4a71-937c-2e41df87c9da" width=45%> |



***
## Summary
This will connect an In-Situ RDOBlue probe to the CM02 and give readings of dissolved oxygen concentration and dissolved oxygen saturation.

## Wiring & setup instructions
1. Feed the sensor cable through the appropriate gland in the CM02 enclosure.
2. Connect the wires from the sensor into the terminals on the `CM02-RDOBlue` card. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

| Wire colour | `CM02-RDOBlue` Terminal|
| :---: | :---:|
| Black | Black |
| Blue | Blue |
| Green | Green |
| Red | Red |

3. Terminate the unused earth cable to ensure it cannot cause shorting. It has no purpose in this application.
4. Insert the card into a card slot on the CM02 core board with the _cable towards the nearest, outer edge of the enclosure_.
5. Switch on the CM02.\
The dissolved oxygen card will be automatically detected. To confirm this, the installer app will display the new parameter on the home screen and the core board screen will add this parameter to the cycling display of status updates.

### Calibration
No calibration is required.