> [!NOTE]
> This page is in development.
***

|||
| ---: | --- |
| **Component name** | ProMinent Gamma XL dosing pump |
| **Function** | Chemical dosing |
| **Component image** | <img src="https://github.com/user-attachments/assets/43d1ab93-198c-4a0d-9ed1-a4ce5abb2c01" width=35%>
| **CM02 card required** | `CM02-ProMinentGXL`|
| **CM02 card wiring** | <img src="" width=45%> |

***
## Summary
This will control a Prominent Gamma XL dosing pump. The dose rate of the pump is controlled via this card and errors are outputted from the pump to the CM02 for: diaphragm rupture, no fluid in diaphragm (air lock or no chemical to dose) and a general error.


## Wiring & setup instructions
> [!WARNING]
> Disconnect power from the CM02 before inserting cards.

1. Feed the sensor cable through the appropriate gland in the CM02 enclosure.
2. Connect the wires from the sensor into the terminals on the `CM02-Conductivity` card. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

> [!WARNING]
> Take care to not confuse the two yellow wires. One is paired with a clear wire, one is individual.

| Wire colour | `CM02-Conductivity` Terminals |
| :---: | :---:|
| Green | Grn |
| Red | Red |
| Yellow (individual) | Yel |
| Blue | Blu |
| Clear | Clr |
| Yellow (paired) | Yel |
| Yellow Green | GND |

3. Terminate all other wires that are unused to ensure they cannot cause shorting.
4. Insert the turbidity card into a card slot on the CM02 core board with the cable towards the nearest, outer edge of the enclosure.
5. Switch on the CM02.\
The redox card will be automatically detected. To confirm this, the installer app will display the new parameter on the home screen and the core board screen will add this parameter to the cycling display of status updates.

### Calibration
No calibration is required.