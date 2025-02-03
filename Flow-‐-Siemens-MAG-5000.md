***
|||
| ---: | --- |
| **Component name** | Siemens MAG 5000 (24V & 230V)|
| **Function** | Flow measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/28c5a8b4-cb3a-4931-ae2a-98d95eafd0e3" width=30%>
| **CM02 card required** | `FlowP-B`|
| CM02 card image | <img src="https://github.com/user-attachments/assets/1a9f17ff-12d9-4818-bd98-9c05f79a2b39" width=30%> |

***
## Summary
This will connect a Siemens Magflow meter to the CM02. It counts pulses from the flow meter with a default scaling of 100 litres (0.1 m3) per pulse.
It can be used with the 24V (11-30V DC or 11-24V AC) or 230V (115 to 230V AC) versions.
> [!NOTE] 
> Note that the pulse duration from the flowmeter must be set to 25 milliseconds or greater. This can be viewed / modified in the flowmeter setup. By default, the factory setting is 66 milliseconds.\
> The manual for the MAG 5000 can be found [here](https://cache.industry.siemens.com/dl/files/683/109810683/att_1103281/v1/A5E02338368en_MAG_5000-6000_OI_en-US.pdf). Refer to page 38 for wiring instructions.

## Wiring & setup instructions
> [!WARNING] 
> Disconnect power from the CM02 before inserting cards.\
> Card must be inserted in correct orientation and location. See [____].\
> This will be displayed on the CM02 core board screen and in the app.
1. Connect the flowmeter terminals to the power supply. This power supply can be the CM02 core board or an external supply.

| 24V Flow meter terminals | 24V Power supply terminals|
| :---: | :---: |
| 1 | + |
| 2 | - |
| Earth/Ground | Earth/Ground |

| 230V Flow meter terminals | 230V Power supply terminals |
| :---: | :---: |
| L1 | Line/Live (Brown) |
| 2 | Neutral (Blue) |
| Earth/Ground | Earth/Ground |

2. Feed the signal cable from flow meter through the appropriate gland in the CM02 enclosure.
3. Select a flow card (labelled `FlowP-B`)
4. Connect the wires from the flow meter sensor into the terminals on the card. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

| Flow meter terminal | CM02 FlowP-B terminal|
| :---: | :---: |
| 57 | R |
| 56 | S |


5. Insert the card into a card slot on the CM02 core board with the cable towards the nearest, outer edge of the enclosure.
6. Switch on the CM02. The CM02 will automatically detect the sensor is connected. [This will be confirmed...]
[shows flow on screen? ]
The Aqualabo turbidity sensor will be automatically detected and will start reading both turbidity and temperature. This will be displayed on the CM02 core board screen and in the app.\

### Calibration
No calibration is required.\
[Diagram MAG 5000 terminals 24 V & 230V labelled] [Diagram CM02 flow card terminals labelled]

<p align="center">
  <img width=40% src="https://github.com/user-attachments/assets/ba45418f-7697-48ef-9308-58481871a0cb">
  <img width=40% src="https://github.com/user-attachments/assets/2f9cf468-2a5a-4bca-8e69-80339f2f37b3">
</p>