***
> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**

|||
| ---: | --- |
| **Component name** | Siemens MAG 5000 (24V & 230V)|
| **Function** | Flow measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/28c5a8b4-cb3a-4931-ae2a-98d95eafd0e3" width=30%>
| **CM02 card required** | `FlowP`|
| **CM02 card wiring** | <img src="https://github.com/user-attachments/assets/58cf5e43-d80c-4ae5-be35-5cb228e05217" width=45%> <img width=3%> <img src="https://github.com/user-attachments/assets/da942d42-9ccd-491c-93dd-1558f831f8bb" width=45%> |



***
## Summary
Connect a Siemens MAG flow meter. It counts pulses from the flow meter with a default scaling of 100 litres (0.1 m3) per pulse.
It can be used with the 24V (11-30V DC or 11-24V AC) or 230V (115 to 230V AC) versions.
> [!NOTE] 
> Note that the pulse duration from the flowmeter must be set to 25 milliseconds or greater. This can be viewed / modified in the flowmeter setup. The factory setting is 66 milliseconds.\
> The manual for the MAG 5000 can be found [here](https://cache.industry.siemens.com/dl/files/683/109810683/att_1103281/v1/A5E02338368en_MAG_5000-6000_OI_en-US.pdf). Refer to page 38 for wiring instructions.

## Wiring & setup instructions
1. Connect the flowmeter terminals to the power supply. On newer `FlowP` cards, 24V supply terminals are included. Otherwise the power supply can be the CM02 core board or an external supply.

| 24V Flow meter terminals | 24V Power supply terminals|
| :---: | :---: |
| 1 | 24V |
| 2 | 0V |

| 230V Flow meter terminals | 230V Power supply terminals |
| :---: | :---: |
| L1 | Line/Live (Brown) |
| 2 | Neutral (Blue) |
| Earth/Ground | Earth/Ground |

2. Connect the flow meter into the terminals on the `FlowP` card.

| Flow meter terminal | CM02 `FlowP` terminal|
| :---: | :---: |
| 57 | R |
| 56 | S |

3. Set the pulse-per-volume dial on the `FlowP` card to match the flowmeter output (newer cards only).
4. Terminate unused wires to prevent shorting.
5. Insert the card into the CM02 core board, with the _terminals towards the outer edge of the enclosure_.
6. Switch on the CM02 and check the card is shown on the cycling display on the core board screen.


<p align="center">
  <img width=50% src="https://github.com/user-attachments/assets/ba45418f-7697-48ef-9308-58481871a0cb">
</p>

### Calibration
Confirm that the flow per pulse output from the flowmeter is set to match the input expected by the CM02. The default is 100 litres (0.1 m<sup>3</sup>) per pulse.

No other calibration is required.
