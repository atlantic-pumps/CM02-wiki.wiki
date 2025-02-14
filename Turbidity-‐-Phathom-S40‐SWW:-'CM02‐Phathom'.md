***
|||
| ---: | --- |
| **Component name** | Phathom S40-SWW quadbeam turbidity sensor |
| **Function** | Turbidity (& TSS) measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/4c293eca-db50-486c-98e1-73ad019393ab" width=30%>
| **CM02 card required** | `CM02-Phathom`|
| CM02 card image | <img src="https://github.com/user-attachments/assets/30e0c8f1-294f-43e4-be03-83239ddf904a" width=30%> |

***
## Summary
This card will connect a Phathom S40-SWW quadbeam turbidity sensor to the CM02 and give a reading in NTU.\
Total suspended solids is also measured via turbidity. Lab analysis of a sample can determine the multiplier relationship between NTU and milligrams per litre (mg/l) for a specific application. This multiplier is then added onto the Senteos portal so that the readings measured in NTU are displayed in mg/l.

> [!NOTE]
> This sensor is dimensionally incompatible with the Envirohub Monitoring Unit (MU) range. Please use the [Aqualabo Turbidity sensor](https://github.com/atlantic-pumps/CM02-wiki/wiki/Turbidity-%E2%80%90-Aqualabo-Sensor) for this application.

## Wiring & setup instructions
> [!WARNING]
> Disconnect power from the CM02 before inserting cards.

1. Feed the turbidity sensor cable through the appropriate gland in the CM02 enclosure.
2. Connect the wires from the turbidity sensor into the terminals on the `CM02-Phathom` card. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

| Wire colour | `CM02-Phathom` Terminal label|
| :---: | :---:|
| Blue | Blue |
| Green | Green |
| Yellow | Yellow |
| Black | Black |

3. Terminate all other coloured wires that are unused to ensure they cannot cause shorting.
4. Insert the turbidity card into a card slot on the CM02 core board with the cable towards the nearest, outer edge of the enclosure.
5. Switch on the CM02.\
The turbidity card will be automatically detected. To confirm this, the installer app will display the new parameter on the home screen and the core board screen will add this parameter to the cycling display of status updates.


<p align="center">
<img src="https://github.com/user-attachments/assets/d723a733-781c-440e-b1f4-5d0e687108d2" width=40%>
</p>

### Calibration
This sensor is calibrated when first dispatched by your EnviroHub provider and recalibration should not be required during the product life.