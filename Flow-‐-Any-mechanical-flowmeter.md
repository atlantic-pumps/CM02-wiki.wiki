> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**

***
|||
| ---: | --- |
| **Component name** | Mechanical Flowmeter |
| **Function** | Flow measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/376c24db-c8d6-4b09-80d2-2d1ca9d7944f" width=30%>
| **CM02 card required** | `FlowP`|
| CM02 card image | <img src="https://github.com/user-attachments/assets/e519a3d3-5027-476d-a472-62f7eaf900f9" width=45%> |

***
## Summary
This card counts pulses from the flow meter. The default scaling is 100 litres (0.1 m3) per pulse.

## Wiring & setup instructions
1. Feed the signal cable from flow meter through the appropriate gland in the CM02 enclosure.
2. Connect the wires from the flow meter sensor into the terminals on the `FlowP` card.
The flowmeter terminals are unpolarised so can be connected either way round into the card terminals.

| Flow meter terminal | CM02 `FlowP` terminal|
| :---: | :---: |
| Either | R |
| Either | S |

3. Insert the card into a card slot on the CM02 core board with the _cable towards the nearest, outer edge of the enclosure_.
4. Terminate all other wires that are unused to ensure they cannot cause shorting.
6. Switch on the CM02.\
The CM02 will automatically detect the flow card is inserted. To confirm this, the installer app will display the new parameter on the home screen and the core board screen will add this parameter to the cycling display of status updates.


### Calibration
No calibration is required.\
Confirm flow per pulse from flowmeter matches the value expected by the CM02.