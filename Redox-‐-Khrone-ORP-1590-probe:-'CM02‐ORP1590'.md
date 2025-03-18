***
|||
| ---: | --- |
| **Component name** | Khrone SMARTPAT ORP 1590 probe |
| **Function** | Redox measurement |
| **Component image** | <img src="https://github.com/user-attachments/assets/43cd7522-1c4e-4687-9e78-7befffdd5370" width=30%>
| **CM02 card required** | `CM02-ORP1590`|
| CM02 card image | <img src="https://github.com/user-attachments/assets/64f036a4-adbd-4762-89bc-5371d7b5e2a9" width=30%> 
<img src="https://github.com/user-attachments/assets/2eb35676-8edd-4655-bbdb-29540bbd86c1"  width=30%> |

***
## Summary
This will connect a Khrone ORP 1590 probe to the CM02 and output the ORP reading in millivolts.

## Wiring & setup instructions
> [!WARNING]
> Disconnect power from the CM02 before inserting cards.

1. Feed the sensor cable through the appropriate gland in the CM02 enclosure.
2. Connect the wires from the sensor into the terminals on the `CM02-ORP1590` card. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

| Wire colour | `CM02-ORP1590` Terminals |
| :---: | :---:|
| White | Wht |
| Clear | Clr |
| Green Yellow | G/Y|

3. Terminate all other wires that are unused to ensure they cannot cause shorting.
4. Insert the turbidity card into a card slot on the CM02 core board with the cable towards the nearest, outer edge of the enclosure.
5. Switch on the CM02.\
The redox card will be automatically detected. To confirm this, the installer app will display the new parameter on the home screen and the core board screen will add this parameter to the cycling display of status updates.

<p align="center">
<img src="https://github.com/user-attachments/assets/2eb35676-8edd-4655-bbdb-29540bbd86c1" width=40%>
</p>

### Calibration
No calibration is required.