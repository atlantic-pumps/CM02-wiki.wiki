***
> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**

|||
| ---: | --- |
| **Component name** | Siemens MAG 8000 |
| **Function** | Flow measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/e525210b-5c26-493c-b9cb-5b6f016cf16a" width=30%>
| **CM02 card required** | `FlowP`|
| **CM02 card wiring** | <img src="https://github.com/user-attachments/assets/58cf5e43-d80c-4ae5-be35-5cb228e05217" width=45%> <img width=3%> <img src="https://github.com/user-attachments/assets/bdfc1d13-64d2-4660-ba25-6a56f327676f" width=45%> |

***
## Summary
Connect a Siemens MAG 8000 flowmeter. It counts pulses from the flow meter with a default scaling of 100 litres (0.1 m<sup>3</sup>) per pulse.

> [!NOTE] 
> Note that the pulse duration from the flowmeter must be set to 25 milliseconds or greater. This can be viewed / modified in the flowmeter setup. The factory setting is 66 milliseconds.\
> The manual for the MAG 8000 can be found [here](https://cache.industry.siemens.com/dl/files/781/109769781/att_993156/v1/A5E03071515-AFen_MAG_8000_OI_en-US.pdf). Refer to page 35 for wiring instructions.

## Wiring & setup instructions
1. Connect the flow meter into the terminals on the `FlowP` card.

| Flow meter terminal | CM02 FlowP-B terminal|
| :---: | :---: |
| 57 | R |
| 56 | S |
| Cable clamp in flowmeter | 0VDC on `CM02-PSU24` card |

2. Set the pulse-per-volume dial on the `FlowP` card to match the flowmeter output (newer cards only).
3. Terminate unused wires to prevent shorting.
4. Insert the card into the CM02 core board, with the _terminals towards the outer edge of the enclosure_.
5. Switch on the CM02 and check the card is shown on the cycling display on the core board screen.

<p align="center">
  <img width=50% src="https://github.com/user-attachments/assets/906b5e6a-bea6-4a74-a1d7-e006397bf6c4">
</p>

### Calibration
Confirm that the flow per pulse output from the flowmeter is set to match the input expected by the CM02. The default is 100 litres (0.1 m<sup>3</sup>) per pulse.

No other calibration is required.
