***
> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**


|||
| ---: | --- |
| **Component name** | Digital input e.g. Machine selector switch|
| **Function** | On/off |
| **Component image** | <img src="https://github.com/user-attachments/assets/5bb8dd0b-b9ca-430c-9e08-4e592f95285c" width=20%>
| **CM02 card required** | `CM02-Switch`|
| **CM02 card wiring** | <img src="https://github.com/user-attachments/assets/924ae6dd-2b3d-46a9-9091-531511ac2e65" width=45%> |


***
## Summary
This will provide one input. \
The input can accept voltages of 3-30V DC and is high impedance pulled down. A low current 3.3V output supply is provided if required.\
Any card labelled "Selector Switch" will show as a machine selector switch on the Senteos portal. Configurators for systems containing a selector switch will label this automatically and the label can also be manually set in the EnviroHub Installer app.

### Electrical specification
* Input: 3 – 30V DC +/- 5%
* Input sink current: up to 3mA
* Both input terminals feature clamp diodes to limit damage when incorrectly connected.

## Wiring & setup instructions
1. Feed the sensor cable through the appropriate gland in the CM02 enclosure.
2. Connect the wires from the actuator into the terminals on the card `CM02-Switch`. Use a pair of long nose pliers to depress the white toggle on each terminal as the wires are inserted.

| Connections | `CM02-Switch` Terminals |
| :---: | :---:|
| Input | In |
| Output signal | Source|

3. Terminate all other wires that are unused to ensure they cannot cause shorting.
> [!NOTE]
> Actuator cards including the `CM02-Switch` must be inserted in the correct position on the core board. This is for the CM02 to identify the correct output where more than one of the same card is installed. Refer to the card locations for [standard configurations](https://github.com/atlantic-pumps/CM02-wiki/wiki/Inputs-&-Outputs#standard-setup-configurations).
4. Insert the card into the card slot on the CM02 core board with the _cable towards the nearest, outer edge of the enclosure_.
5. Switch on the CM02.  The card will be automatically detected and the status of the input and output terminals be displayed on the CM02 core board screen and in the app.