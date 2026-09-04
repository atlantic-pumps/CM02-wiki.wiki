***
> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**


|||
| ---: | --- |
| **Component name** | S410 Broadley James pH probe |
| **Function** | pH measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/2b1c5a81-3190-46e9-90ab-e39b96a55956" width=30%>
| **CM02 card required** | `CM02-PH1`|
| **CM02 card wiring** | <img src="https://github.com/user-attachments/assets/379cb0f6-49a4-4a33-9265-ffccbc763c50" width=45%> <img width=3%> <img src="https://github.com/user-attachments/assets/326e63d3-9c80-4faa-8a69-57bb10e05309" width=45%>|
| **Max Pressure** | 10 bar |

***
## Summary
Connect a Broadley James pH sensor. 

## Wiring & setup instructions
1. The pH sensor uses coaxial cable. Connect the core and sheath into the corresponding terminals on the `CM02-PH1` card.

| pH sensor wire | `CM02-PH1` terminals|
| :---: | :---: |
| Core | Core |
| Sheath | Sheath |

3. Insert the card into the CM02 core board, with the _terminals towards the outer edge of the enclosure_.
4. Switch on the CM02 and check the card is shown on the cycling display on the core board screen.
5. The pH sensor will require calibration for use. Refer to the calibration instructions.

## pH Calibration
> [!NOTE]
> At least two buffer solutions should be used, ideally three.
1. Submerge the detector end of the pH sensor into one of three buffer solutions - pH 4.01, pH 7.00, or pH 10.01.
2. Open the `EnviroHub Installer app` and connect to the CM02.
3. Find the pH sensor in the parameter list and wait for the pH reading to stabilise.
5. Select `Calibrate`.\
The CM02 will beep for a few seconds whilst it records measurements. After 10-15 seconds, the new calibrated pH value will appear in the app.
6. Repeat this process for other buffer solutions as required to complete the calibration. Rinse the sensor with water before submerging in a different buffer solution.

<p align="center">
<img src="https://github.com/user-attachments/assets/dcbf9d0a-ba7b-4ee5-b501-d83d19136013" width=30%>
</p>