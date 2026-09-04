***
> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**


|||
| ---: | --- |
| **Component name** | Phathom S40-SWW quadbeam turbidity sensor |
| **Function** | Turbidity (& TSS) measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/4c293eca-db50-486c-98e1-73ad019393ab" width=30%>
| **CM02 card required** | `CM02-Phathom`|
| **CM02 card wiring** | <img src="https://github.com/user-attachments/assets/b05e9a72-7a58-4d20-a350-fbb242c8b84c" width=45%> |

***
## Summary
Connect a Phathom S40-SWW quadbeam turbidity sensor and output turbidity in NTU.\
Total suspended solids is also measured via turbidity. This sensor applies an estimated scaling factor to the NTU value to convert to mg/litre.

> [!NOTE]
> This sensor is dimensionally incompatible with the Envirohub Monitoring Unit (MU) range. Please use the [Aqualabo Turbidity sensor](https://github.com/atlantic-pumps/CM02-wiki/wiki/Turbidity-%E2%80%90-Aqualabo-Sensor) for this application.

## Wiring & setup instructions
1. Connect the turbidity sensor into the terminals on the `CM02-Phathom` card. 

| Wire colour | `CM02-Phathom` Terminal label|
| :---: | :---:|
| Blue | Blue |
| Green | Green |
| Yellow | Yellow |
| Black | Black |

2. Terminate unused wires to prevent shorting.
3. Insert the card into the CM02 core board, with the _terminals towards the outer edge of the enclosure_.
4. Switch on the CM02 and check the card is shown on the cycling display on the core board screen.

### Calibration
This sensor is calibrated when first dispatched by your EnviroHub provider and recalibration should not be required during the product life.