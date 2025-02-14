***
|||
| ---: | --- |
| **Component name** | Siemens MAG 5000 (24V & 230V)|
| **Function** | Flow measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/28c5a8b4-cb3a-4931-ae2a-98d95eafd0e3" width=30%>
| **CM02 card required** | `FlowP`|
| CM02 card image | <img src="https://github.com/user-attachments/assets/1a9f17ff-12d9-4818-bd98-9c05f79a2b39" width=30%> |

***
## Summary
This will connect a Siemens Magflow meter to the CM02. It counts pulses from the flow meter with a default scaling of 100 litres (0.1 m3) per pulse.
It can be used with the 24V (11-30V DC or 11-24V AC) or 230V (115 to 230V AC) versions.
> [!NOTE] 
> Note that the pulse duration from the flowmeter must be set to 25 milliseconds or greater. This can be viewed / modified in the flowmeter setup. The factory setting is 66 milliseconds.\
> The manual for the MAG 5000 can be found [here](https://cache.industry.siemens.com/dl/files/683/109810683/att_1103281/v1/A5E02338368en_MAG_5000-6000_OI_en-US.pdf). Refer to page 38 for wiring instructions.

## Wiring & setup instructions
> [!WARNING] 
> Disconnect power from the CM02 before inserting cards.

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
3. Connect the wires from the flow meter sensor into the terminals on the `FlowP` card. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

| Flow meter terminal | CM02 FlowP-B terminal|
| :---: | :---: |
| 57 | R |
| 56 | S |

4. Insert the card into a card slot on the CM02 core board with the _cable towards the nearest, outer edge of the enclosure_.
5. Terminate all other wires that are unused to ensure they cannot cause shorting.
6. Switch on the CM02.\
The CM02 will automatically detect the flow card is inserted. To confirm this, the installer app will display the new parameter on the home screen and the core board screen will add this parameter to the cycling display of status updates.


<p align="center">
  <img width=40% src="https://github.com/user-attachments/assets/ba45418f-7697-48ef-9308-58481871a0cb">
  <img width=40% src="https://github.com/user-attachments/assets/58cf5e43-d80c-4ae5-be35-5cb228e05217">
</p>

### Calibration
Confirm that the flow per pulse output from the flowmeter is set to match the input expected by the CM02. The default is 100 litres (0.1 m<sup>3</sup>) per pulse.

No other calibration is required.
