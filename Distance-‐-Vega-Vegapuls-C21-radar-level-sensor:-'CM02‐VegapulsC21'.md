***
> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**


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

The sensor output will update once per minute.

### Calibration
No calibration is required.

When first unboxed, the sensor scaling should be checked. This is not required for any subsequent use once set.
Checking the scaling will require bluetooth connection to the sensor using the [VEGA Tools app](https://play.google.com/store/apps/details?id=com.vega.seriennrsuche&hl=en_GB) (not the EnviroHub Installer app).

**To use the VEGA app, the sensor must be disconnected from the CM02 and connected to a 24V DC supply instead.** The CM02 only supplies power to the sensor once per minute to take a reading, then disconnects power, which would disrupt the bluetooth connection to the sensor.

1. Connect the sensor to the 24V DC supply as below:

| Wire colour | `24V DC` Terminals |
| :---: | :---:|
| Brown | + |
| Blue | - |
| Other | Unconnected |

2. Install and open the VEGA Tools app. Check Bluetooth on your device is turned on.
3. Select `Setup & Diagnosis`. (A login is not required.)
4. Available sensors will display. Select the sensor to connect.
5. Enter the bluetooth password. This is a 6 digit code printed on the sensor.
6. Once connected, select `Setup` then `Adjustment`.
7. Confirm / Change the maximum value is `15.0 metres`.
8. Close the app to disconnect.

The sensor is ready to use and this setting will need to be set again.
<p align="center">
<img src="https://github.com/user-attachments/assets/9d6296f3-8d71-45a7-aad7-e9cd76fc3a11" width=20%>
</p>

### Senteos
The sensor measures the distance between the surface and the top surface of the fluid. This can be easily converted to show the depth of the fluid instead on Senteos. Apply a scaling factor and offset in the setup page for this specific parameter on the Senteos portal.
> **Fluid depth = (Distance between sensor face and base of container) - (Measured distance)**

| Offset | Scaling factor |
| :---:| :---: |
| Distance between sensor face and base of container | -1 |

<p align="center">
<img src="https://github.com/user-attachments/assets/aa252273-7bc6-42e3-937d-342f15bdd7da" width=40%>
</p>