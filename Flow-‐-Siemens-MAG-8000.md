***
|||
| ---: | --- |
| **Component name** | Siemens MAG 8000 |
| **Function** | Flow measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/e525210b-5c26-493c-b9cb-5b6f016cf16a" width=30%>
| **CM02 card required** | `FlowP-B`|
| CM02 card image | <img src="https://github.com/user-attachments/assets/1a9f17ff-12d9-4818-bd98-9c05f79a2b39" width=30%> |

***
## Summary
This will connect a Siemens Magflow meter to the CM02. It counts pulses from the flow meter with a default scaling of 100 litres (0.1 m3) per pulse.

> [!NOTE] 
> Note that the pulse duration from the flowmeter must be set to 25 milliseconds or greater. This can be viewed / modified in the flowmeter setup. By default, the factory setting is 66 milliseconds.\
> The manual for the MAG 5000 can be found [here](https://cache.industry.siemens.com/dl/files/781/109769781/att_993156/v1/A5E03071515-AFen_MAG_8000_OI_en-US.pdf). Refer to page 35 for wiring instructions.

## Wiring & setup instructions
> [!WARNING] 
> Disconnect power from the CM02 before inserting cards.\
> Card must be inserted in correct orientation and location. See [____].\
>Flow per pulse on the flowmeter must match the value used in the CM02.
1. Feed the signal cable from flow meter through the appropriate gland in the CM02 enclosure.
3. Connect the wires from the flow meter sensor into the terminals on the `FlowP-B` card. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

| Flow meter terminal | CM02 FlowP-B terminal|
| :---: | :---: |
| 57 | R |
| 56 | S |
| Earth | 0VDC on `CM02-PSU24` card |

> Installing the earth into the 0VDC of the `CM02-PSU24` card is an undesirable method and will be resolved in a future update.

5. Insert the card into a card slot on the CM02 core board with the cable towards the nearest, outer edge of the enclosure.
6. Switch on the CM02.\
The CM02 will automatically detect the sensor card is inserted. To confirm this, the installer app will display the new parameter on the home screen and the core board screen will add this parameter to the cycling display of status updates.

### Calibration
No calibration is required.\


[Diagram MAG 8000 terminals labelled] [Diagram CM02 flow card terminals labelled]
<p align="center">
  <img width=40% src="https://github.com/atlantic-pumps/CM02-wiki/blob/master/images/mag8000/mag8000.jpg">
  <img width=40% src="https://github.com/user-attachments/assets/47f5156c-04e5-40e0-97cd-b357fb393377">
</p>
