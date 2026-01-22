***
|||
| ---: | --- |
| **Component name** | Vega Vegapuls C21 radar level sensor |
| **Function** | Distance / Depth measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/3712b424-e61b-4eb2-a318-e2f4d836c5cc" width=30%>
| **CM02 card required** | `CM02-VegapulsC21`|
| CM02 card wiring | <img src="https://github.com/user-attachments/assets/a842af85-9f86-4e21-bd7f-ba6224358c30" width=45%> |


***
## Summary
This will connect a Vega Vegapuls C21 radar level sensor to the CM02 and give the distance from the sensor in millimetres.  This can be displayed on the Senteos online portal to show IBC fill levels, tank levels, river height or another physical value.

<p align="center">
<img src="https://github.com/user-attachments/assets/540caa04-c448-4b2f-8950-af3a4e4e017e" width=30%>
</p>

## Wiring & setup instructions
> [!WARNING]
> Disconnect power from the CM02 before inserting cards.

> [!NOTE]
> Sensor settings should not be changed from factory defaults.

1. If mounting the sensor on IBC, position the sensor as shown with the logo in the matching orientation. This is to prevent interference from the framework.

<p align="center">
<img src="https://github.com/user-attachments/assets/ed0a8108-6556-4431-a7c8-420aeb00713d" width=30%>
<img src="https://github.com/user-attachments/assets/f09348d7-5936-45bd-ae04-07bee8beb6b4" width=30%>
</p>

2. Feed the sensor cable through the appropriate gland in the CM02 enclosure.
3. Connect the wires from the sensor into the terminals on the `CM02-VegapulsC21` card. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

| Wire colour | `CM02-VegapulsC21` Terminals |
| :---: | :---:|
| Blue | Blue |
| Brown | Brn |
| Black | Blk |

4. Terminate all other wires that are unused to ensure they cannot cause shorting.
5. Insert the card into a card slot on the CM02 core board with the cable towards the nearest, outer edge of the enclosure.
6. Switch on the CM02.\
The card will be automatically detected. To confirm this, the installer app will display the new parameter on the home screen and the core board screen will add this parameter to the cycling display of status updates.

### Calibration
No calibration is required. Sensor settings must not be changed or outputs may not be compatible with CM02.

### Senteos
To display the measured value on the Senteos portal as depth of fluid instead of distance of fluid from sensor, apply a scaling factor and offset in the setup page for this specific parameter on the Senteos portal.

| Conversion | Offset | Scaling factor |
| :---:| :---: | :---:|
| Fluid depth = (Distance between sensor face and base of container) - (Measured distance) | Distance between sensor face and base of container | -1 |

#### For an IBC
For a standard 1m<sup>3</sup> plastic IBC, the distance from the base of the IBC to the top is 960mm. Add the distance between the sensor face and the top of the IBC to 960mm to get the total distance between sensor face and base of IBC.