***
> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**


|||
| ---: | --- |
| **Component name** | Aqualabo NTU sensor |
| **Function** | Turbidity measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/3256b76f-9658-4cf8-9663-d84df8c293a9" width=30%>
| **CM02 card required** | `CM02-Turbidity`|
| **CM02 card wiring** | <img src="https://github.com/user-attachments/assets/1f3752a9-4aba-4f87-82e0-75be652d05e0" width=45%> <img width=3%> <img src="https://github.com/user-attachments/assets/a67b1773-925c-4798-b51f-59598226cf39" width=45%>|
| **Max Pressure** | 5 bar |

***
## Summary
Connect an Aqualabo turbidity sensor to output turbidity in NTU.

## Wiring & setup instructions
1. Connect the turbidity sensor into the terminals on the `CM02-Turbidity` card.

| Wire colour | `Turbidity` Terminals|
| :---: | :---:|
| Black | Black |
| White | White |
| Green | Green |
| Red | Red |

2. Terminate unused wires to prevent shorting and insulate or remove any exposed length of the metal stranded sheath to prevent shorting.
3. Insert the card into the CM02 core board, with the _terminals towards the outer edge of the enclosure_.
4. Switch on the CM02 and check the card is shown on the cycling display on the core board screen.

### Cable extension
The cable supplied with the Aqualabo turbidity sensor may not be long enough for the application and the cable recommended for any extension is EN50575. This will contain wire colour identification that matches the colours used in the sensor cable. This is preferable over H07 cable to avoid confusion with non-matching colours.

### Calibration
No calibration is required.