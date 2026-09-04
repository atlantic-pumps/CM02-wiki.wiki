***
> [!WARNING]
> **Power MUST be disconnected from the CM02 for 10+ seconds before inserting/removing cards.**


|||
| ---: | --- |
| **Component name** | Digital input e.g. Machine selector switch|
| **Function** | On/off |
| **Component image** | <img src="https://github.com/user-attachments/assets/5bb8dd0b-b9ca-430c-9e08-4e592f95285c" width=20%>
| **CM02 card required** | `CM02-Switch`|
| **CM02 card wiring** | <img src="https://github.com/user-attachments/assets/4eb790f4-445a-48b7-a8d1-d9f2b71f9290" width=45%> <img width=3%> <img src="https://github.com/user-attachments/assets/78a9ef56-42e1-46e9-9bd9-575af8ce032a" width=45%>

***
## Summary
Connect a digital input. \
The input can accept voltages of 3-30V DC and is high impedance pulled down. A low current 3.3V output supply is provided if required.\
Any card labelled "Selector Switch" will show as a machine selector switch on the Senteos portal. Configurators for systems containing a selector switch will label this automatically and the label can also be manually set in the EnviroHub Installer app.

### Electrical specification
* Input: 3 – 30V DC +/- 5%
* Input sink current: up to 3mA
* Both input terminals feature clamp diodes to limit damage when incorrectly connected.

## Wiring & setup instructions
1. Connect the input into the terminals on the card `CM02-Switch`. 

| Connections | `CM02-Switch` Terminals |
| :---: | :---:|
| Input Return | In |
| 3.3V Source | Source|

2. Terminate unused wires to prevent shorting.
3. Insert the card into the CM02 core board, with the _terminals towards the outer edge of the enclosure_.
4. Switch on the CM02 and check the card is shown on the cycling display on the core board screen.