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
> Disconnect power from the CM02 before inserting cards.\
> Card must be inserted in correct orientation and location. See [____].

1. Feed the signal cable from the pH sensor through the appropriate gland in the CM02 enclosure.
2. Select a pH card (labelled `CM02-PH1`)
3. The pH sensor uses coaxial cable. Connect the core and sheath into the corresponding terminals on the card. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

| pH sensor wire | `CM02-PH1` terminals|
| :---: | :---: |
| Core | Core |
| Sheath | Sheath |

4. Insert the card into a card slot on the CM02 core board with the cable towards the nearest, outer edge of the enclosure.
5. Switch on the CM02. The CM02 will automatically detect the sensor is connected. [This will be confirmed...]
[shows flow on screen? ]
The pH sensor will be automatically detected and will start reading ---- . This will be displayed on the CM02 core board screen and in the app.
6. The pH sensor will require calibration for use. Refer to the calibration instructions.

[Photo of core / sheath on coaxial cable]
[Diagram CM02 pH card terminals labelled]

## pH calibration

> [!NOTE]
> An Android device with Bluetooth switched-on is required to carry out calibration.
> The pH sensor to be calibrated must be connected to the CM02 and have been powered on for at least 1 minute.
1. Download and install `Envirohub installer` from the Google PlayStore (not yet available on iOS). 
2. Open the app and allow location permissions. This is necessary to obtain Bluetooth permissions - location data is not collected.
4. In the app, press `Search`.  A list of CM02 devices within range should appear, labelled as `EHCM02-XXX` where `XXX` is the serial number of the CM02 device.
5. Press `Connect`. Wait for up to 15 seconds for all peripheral data to appear on the app.
6. Scroll to the required pH sensor.
7. Submerge the detector end of the pH sensor into one of three buffer solutions - pH 4.01, pH 7.00, or pH 10.01 - and leave submerged for at least 30 seconds or until the pH reading in the app has stopped changing.
8. In the app, press `Calibrate`. The CM02 will beep for a few seconds whilst it records measurements. After 10-15 seconds, the new calibrated pH value will appear in the app.
9. Repeat steps 7-8 with one or two other buffer solutions as required to complete the calibration. Rinse the sensor with water before submerging in a different buffer solution.
