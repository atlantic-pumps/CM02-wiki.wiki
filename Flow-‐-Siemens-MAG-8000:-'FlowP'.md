***
|||
| ---: | --- |
| **Component name** | Siemens MAG 8000 |
| **Function** | Flow measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/e525210b-5c26-493c-b9cb-5b6f016cf16a" width=30%>
| **CM02 card required** | `FlowP`|
| CM02 card image | <img src="https://github.com/user-attachments/assets/1a9f17ff-12d9-4818-bd98-9c05f79a2b39" width=30%> |

***
## Summary
This will connect a Siemens MAG 8000 flowmeter to the CM02. It counts pulses from the flow meter with a default scaling of 100 litres (0.1 m<sup>3</sup>) per pulse.

> [!NOTE] 
> Note that the pulse duration from the flowmeter must be set to 25 milliseconds or greater. This can be viewed / modified in the flowmeter setup. The factory setting is 66 milliseconds.\
> The manual for the MAG 8000 can be found [here](https://cache.industry.siemens.com/dl/files/781/109769781/att_993156/v1/A5E03071515-AFen_MAG_8000_OI_en-US.pdf). Refer to page 35 for wiring instructions.

## Wiring & setup instructions
> [!WARNING] 
> Disconnect power from the CM02 before inserting cards.

1. Feed the signal cable from flow meter through the appropriate gland in the CM02 enclosure.
3. Connect the wires from the flow meter sensor into the terminals on the `FlowP` card. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

| Flow meter terminal | CM02 FlowP-B terminal|
| :---: | :---: |
| 57 | R |
| 56 | S |
| Cable clamp in flowmeter | 0VDC on `CM02-PSU24` card |

> A designated earth terminal will provided on the `FlowP` card in a future update.

5. Insert the card into a card slot on the CM02 core board with the _cable towards the nearest, outer edge of the enclosure_.
6. Terminate all other wires that are unused to ensure they cannot cause shorting.
7. Switch on the CM02.\
The CM02 will automatically detect the flow card is inserted. To confirm this, the installer app will display the new parameter on the home screen and the core board screen will add this parameter to the cycling display of status updates.


<p align="center">
  <img width=40% src="https://github.com/user-attachments/assets/906b5e6a-bea6-4a74-a1d7-e006397bf6c4">
  <img width=40% src="https://github.com/user-attachments/assets/58cf5e43-d80c-4ae5-be35-5cb228e05217">
</p>

### Calibration
Confirm that the flow per pulse output from the flowmeter is set to match the input expected by the CM02. The default is 100 litres (0.1 m<sup>3</sup>) per pulse.

No other calibration is required.
