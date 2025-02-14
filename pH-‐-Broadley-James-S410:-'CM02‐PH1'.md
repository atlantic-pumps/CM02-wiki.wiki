***
|||
| ---: | --- |
| **Component name** | S410 Broadley James pH probe |
| **Function** | pH measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/2b1c5a81-3190-46e9-90ab-e39b96a55956" width=30%>
| **CM02 card required** | `CM02-PH1`|
| CM02 card image | <img src="https://github.com/user-attachments/assets/b2712201-4be2-421b-862e-4dc926559933" width=30%> |

***
## Summary
This will connect a Broadley James pH sensor to the CM02. 

## Wiring & setup instructions
> [!WARNING]
> Disconnect power from the CM02 before inserting cards.

1. Feed the signal cable from the pH sensor through the appropriate gland in the CM02 enclosure.
2. The pH sensor uses coaxial cable. Connect the core and sheath into the corresponding terminals on the `CM02-PH1` card. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

| pH sensor wire | `CM02-PH1` terminals|
| :---: | :---: |
| Core | Core |
| Sheath | Sheath |

3. Insert the card into a card slot on the CM02 core board with the _cable towards the nearest, outer edge of the enclosure_.
4. Switch on the CM02.\
The pH card will be automatically detected. To confirm this, the installer app will display the new parameter on the home screen and the core board screen will add this parameter to the cycling display of status updates.
5. The pH sensor will require calibration for use. Refer to the calibration instructions.

<p align="center">
<img src="https://github.com/user-attachments/assets/379cb0f6-49a4-4a33-9265-ffccbc763c50" width=40%>
</p>

## pH Calibration

> [!NOTE]
> An Android device with Bluetooth switched-on is required to carry out calibration.
> The pH sensor to be calibrated must be connected to the CM02 and have been powered on for at least 1 minute.
1. Submerge the detector end of the pH sensor into one of three buffer solutions - pH 4.01, pH 7.00, or pH 10.01.
2. Open the `EnviroHub Installer app` and press `Search`. A list of CM02 devices within range should appear, labelled as `EHCM02-XXX` where `XXX` is the serial number of the CM02 device.
3. Press `Connect`. Wait for up to 15 seconds for all peripheral data to appear on the app.
4. Find the pH sensor in the parameter list and wait for the pH reading to stabilise.
5. Select `Calibrate`.\
The CM02 will beep for a few seconds whilst it records measurements. After 10-15 seconds, the new calibrated pH value will appear in the app.
6. Repeat this process for one or two other buffer solutions as required to complete the calibration. Rinse the sensor with water before submerging in a different buffer solution.

<p align="center">
<img src="https://github.com/user-attachments/assets/dcbf9d0a-ba7b-4ee5-b501-d83d19136013" width=30%>
</p>